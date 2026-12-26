# Export and install

[中文](Export-and-Install-CN)

This page explains the export formats, how to install a certificate on common servers, and how to make devices trust your root CA. You can export SSL certificates you manage and the certificates of CAs available to you. Private keys of CAs can only be exported by their owner and by superadmins.

## Which file do I need

| Purpose | Export | Private key |
| --- | --- | --- |
| nginx, Apache | Full chain | PEM |
| Tomcat, Java | Full chain, combined into a PKCS#12 keystore | PEM |
| Windows, IIS | PFX, plus the certificate of the issuing CA | In the PFX |
| Make a device trust your certificates | **Certificate** of the root CA | Never |
| Client certificate on iPhone, iPad, Mac | Apple profile | In the profile |

## Export

1. Open **SSL certificates** or **CA certificates** and select **Export** in the row.
2. Select a certificate format, or fill in the lower part for the private key.

![Export dialog with five numbered areas](images/export-dialog.en.png)

1. Root the devices trust, shown only when there is a choice
2. Certificate files
3. Profile that makes Apple devices trust the CA
4. Format of the private key
5. Confirmation of your identity

### Certificate files

These contain no secret and need no confirmation.

| Format | Content |
| --- | --- |
| Certificate | The certificate alone, as PEM (Base64 text) |
| Full chain | The certificate, then the CAs above it without the root. The usual choice for servers |
| Full chain + root | The same, with the root at the end. Only for software that asks for it |
| DER | The certificate alone, in binary form |

The files are named after the UUID, and all three PEM variants have the same name. Rename them right after downloading.

> **Note:** For a root CA, select **Certificate**. **Full chain** leaves out the root and gives you an empty file.

### Choose the root

If a CA in the chain is [cross-signed](Cross-Signing), the certificate can be verified up to more than one root. **Root the devices trust** then appears.

![Choice between the default root and one through cross-signing](images/export-anchor.en.png)

Choose the root that is installed on the clients. **Default** is the root the CA was originally issued by. The choice applies to **Full chain** and **Full chain + root**. The date is the day the first CA certificate in this chain expires.

### Private key

1. Choose the format: **PEM**, **PFX (PKCS#12)** or **Apple profile**.
2. Set the password for the file if the format has one.
3. Enter your **Account password** and select the export button, or select **Confirm with a passkey**, which starts the export right away.

![Confirming with the account password or a passkey](images/export-passkey.en.png)

The passkey button appears once your account has a passkey; see [Sign-in and passkeys](Sign-In-and-Passkeys). An account with neither password nor passkey has to add one first. Every export is recorded in the audit log.

| Format | Content | Protection |
| --- | --- | --- |
| PEM (`.key`) | The key alone, in PKCS#8 format | None. Anyone with the file can use the key |
| PFX (`.pfx`) | Certificate and key, without the CAs | Your PFX password; without one the key is not encrypted |
| Apple profile (`.mobileconfig`) | Certificate and key, optionally the CAs. SSL certificates only, not for Ed25519 | A password you must set. The device asks for it during installation |

![PFX options with compatibility mode switched on](images/export-pfx.en.png)

A PFX is protected with AES-256 and SHA-256. **Compatibility mode** uses 3DES and SHA-1 instead, for older Windows and macOS versions that cannot import the default. Both are outdated: use the mode only when the import fails, and with a strong password.

![Options of the Apple profile with a private key](images/export-identity-profile.en.png)

The Apple profile always uses the older encryption, because the macOS keychain imports nothing else. Choose a strong password for it as well.

## Install on a server

The examples use these files:

- `www.example.com.pem`: **Full chain** of the SSL certificate
- `www.example.com.key`: private key as **PEM**
- `example-root-ca.pem`: **Certificate** of the root CA

Before you start, check that key and certificate belong together. Both commands must print the same value:

```bash
openssl x509 -in www.example.com.pem -noout -pubkey | openssl sha256
openssl pkey -in www.example.com.key -pubout | openssl sha256
```

Allow only the administrator to read the key:

```bash
sudo chown root:root www.example.com.key
sudo chmod 600 www.example.com.key
```

### nginx

```nginx
server {
    listen 443 ssl;
    server_name www.example.com;

    ssl_certificate     /etc/nginx/ssl/www.example.com.pem;
    ssl_certificate_key /etc/nginx/ssl/www.example.com.key;
}
```

Check the configuration, then load it:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### Apache

The module `mod_ssl` must be enabled, on Debian and Ubuntu with `sudo a2enmod ssl`.

```apache
<VirtualHost *:443>
    ServerName www.example.com
    SSLEngine on
    SSLCertificateFile    /etc/ssl/certvault/www.example.com.pem
    SSLCertificateKeyFile /etc/ssl/certvault/www.example.com.key
</VirtualHost>
```

`SSLCertificateFile` takes the full chain; `SSLCertificateChainFile` is not needed. Check with `sudo apachectl configtest`, then restart Apache.

### Tomcat and other Java servers

A PFX exported from CertVault does not contain the issuing CA. Create the keystore from the full chain instead, so that Tomcat sends the whole chain:

```bash
openssl pkcs12 -export -in www.example.com.pem -inkey www.example.com.key \
  -name www.example.com -out server.pfx
```

OpenSSL asks for a password for the keystore. Copy the file to the `conf` directory of Tomcat and add to `conf/server.xml`:

```xml
<Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
           SSLEnabled="true" scheme="https" secure="true">
    <SSLHostConfig>
        <Certificate certificateKeystoreFile="conf/server.pfx"
                     certificateKeystoreType="PKCS12"
                     certificateKeystorePassword="your-password" />
    </SSLHostConfig>
</Connector>
```

If older software insists on the JKS format:

```bash
keytool -importkeystore -srckeystore server.pfx -srcstoretype PKCS12 \
  -destkeystore server.jks -deststoretype JKS
```

### Windows and IIS

1. Export the certificate as **PFX (PKCS#12)** with a password.
2. Export the **Certificate** of the issuing CA and of the root CA, and give both files the extension `.crt`.
3. Open PowerShell as administrator and import the three files:

```powershell
Import-Certificate -FilePath .\example-root-ca.crt -CertStoreLocation Cert:\LocalMachine\Root
Import-Certificate -FilePath .\issuing-ca.crt -CertStoreLocation Cert:\LocalMachine\CA
$password = Read-Host "PFX password" -AsSecureString
Import-PfxCertificate -FilePath .\www.example.com.pfx -CertStoreLocation Cert:\LocalMachine\My -Password $password
```

4. In IIS Manager, select the site, then **Bindings**, and add or edit the binding of type **https**.
5. Choose the imported certificate under **SSL certificate**.

If Windows refuses the PFX although the password is right, export it again with **Compatibility mode**.

### Check the result

```bash
openssl s_client -connect www.example.com:443 -servername www.example.com \
  -verify_hostname www.example.com -CAfile example-root-ca.pem </dev/null
```

The output must contain `Verify return code: 0 (ok)`, and the section `Certificate chain` must list the certificate and the issuing CA. `unable to get local issuer certificate` or `unable to verify the first certificate` usually means that the server sends only its own certificate: use **Full chain**.

## Trust the root CA

Install only the root, never a private key. A device that trusts the root accepts every certificate issued below it, so distribute the file over a channel where nobody can replace it, and compare the fingerprint:

```bash
openssl x509 -in example-root-ca.pem -noout -fingerprint -sha256
```

CertVault shows the same value under **CA certificates**, **Details**, **X.509 details**, **Fingerprints**.

Every CA certificate can also be downloaded without signing in, in DER format:

```bash
curl -fo example-root-ca.der https://certvault.example.com/pki/ca/<UUID>.crt
openssl x509 -inform der -in example-root-ca.der -out example-root-ca.pem
```

### Windows

In a command prompt opened as administrator, for all users of the computer:

```bat
certutil -addstore -f Root example-root-ca.crt
```

Without administrator rights, for your own account: `certutil -user -addstore Root example-root-ca.crt`. In a domain, distribute the root with a group policy under **Public Key Policies**, **Trusted Root Certification Authorities**.

### macOS

```bash
sudo security add-trusted-cert -d -r trustRoot \
  -k /Library/Keychains/System.keychain example-root-ca.pem
```

You can also use the profile from the export dialog:

1. Select **Download .mobileconfig** and double-click the file.
2. Approve it in **System Settings > General > Device Management**, on older versions under **Privacy & Security > Profiles**.
3. If the browser still shows a warning, open Keychain Access and set the root to **Always Trust**.

### iPhone and iPad

1. Open the export dialog of the CA, or of an SSL certificate issued by it, on a computer.
2. Scan the QR code with the camera and open the link in Safari. Allow the download.
3. Open **Settings**, tap **Profile Downloaded** and install it.
4. Go to **Settings > General > About > Certificate Trust Settings** and turn on full trust for the root. Without this step, Safari still shows a warning.

The device must be able to reach the CertVault server. The profile installs the CA and all CAs above it. It is not signed, so **Not Verified** is expected. No profile is available for Ed25519 CAs, which Apple devices do not support.

### Android

The names differ between manufacturers and versions.

1. Copy `example-root-ca.crt` to the device.
2. Open the settings and search for **CA certificate**. It is usually under **Security**, **Encryption & credentials**, **Install a certificate**.
3. Confirm the warning and choose the file.

Since Android 7, apps ignore certificates installed by the user unless their developer allows them. The site may therefore work in the browser but not in an app.

### Debian and Ubuntu

The file must be PEM and its name must end in `.crt`; other files are ignored.

```bash
sudo cp example-root-ca.pem /usr/local/share/ca-certificates/example-root-ca.crt
sudo update-ca-certificates
```

To remove it, delete the file and run `sudo update-ca-certificates --fresh`.

### RHEL, Rocky Linux, AlmaLinux, Fedora

```bash
sudo cp example-root-ca.pem /etc/pki/ca-trust/source/anchors/example-root-ca.crt
sudo update-ca-trust
```

To remove it, delete the file and run `sudo update-ca-trust` again.

### Firefox

Firefox has its own certificate store.

1. Open **Settings**, **Privacy & Security**, and select **View Certificates** in the certificates section.
2. On the **Authorities** tab, select **Import** and choose the root.
3. Select **Trust this CA to identify websites**.

### Java

Java does not use the store of the operating system by default. Import the root into the Java installation your application runs with. `changeit` is the default password.

```bash
sudo keytool -importcert -cacerts -storepass changeit -noprompt \
  -alias example-root-ca -file example-root-ca.pem
```

Restart the application afterwards. To remove the entry, use `keytool -delete -cacerts -alias example-root-ca`. A Java update may replace the store, so repeat the import if the certificate is missing afterwards.

### In a Dockerfile

Containers do not use the certificates of the host. Add the root when building the image.

Debian and Ubuntu:

```dockerfile
FROM debian:13-slim
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates \
    && rm -rf /var/lib/apt/lists/*
COPY example-root-ca.pem /usr/local/share/ca-certificates/example-root-ca.crt
RUN update-ca-certificates
```

Alpine:

```dockerfile
FROM alpine
COPY example-root-ca.pem /usr/local/share/ca-certificates/example-root-ca.crt
RUN apk add --no-cache ca-certificates && update-ca-certificates
```

Java:

```dockerfile
FROM eclipse-temurin:25-jre
COPY example-root-ca.pem /tmp/example-root-ca.pem
RUN keytool -importcert -cacerts -storepass changeit -noprompt \
    -alias example-root-ca -file /tmp/example-root-ca.pem
```

## Problems

| Symptom | Likely cause |
| --- | --- |
| The browser says the issuer is unknown | The root is not installed on this device, or the server does not send the issuing CA |
| The browser says the name does not match | The host name is missing in the subject alternative names. Request a new certificate; renewing does not add names |
| It works in the browser but not in Java, Firefox or a container | These have their own certificate store |
| The PFX cannot be imported | Old software: export with **Compatibility mode** |
| The server does not start and reports a key mismatch | Key and certificate belong to different certificates; use the check above |
