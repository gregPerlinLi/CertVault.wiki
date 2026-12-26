# Quick start

[中文](Quick-Start-CN)

This page takes a running CertVault installation from an empty CA list to a working certificate on a server. Creating the CAs and binding a user needs the admin role. Any user can request and export a certificate. The root is then installed on each device.

The example creates a root CA, an issuing CA below it, and a certificate for `www.example.com`. If CertVault is not installed yet, start with [Docker](Deployment-Docker) or [Kubernetes](Deployment-Kubernetes). The terms are explained in [Concepts](Concepts).

## Sign in

1. Open the address of your CertVault server.
2. Enter your username or email and your password, then select **Sign in**. If your account has a passkey, you can use **Sign in with a passkey** instead.

![Sign-in page with username, password and passkey button](images/start-sign-in.en.png)

## Create the root CA

The root is what devices will trust, so give it a long validity. Its key type is inherited by everything below it and cannot be changed later. Apple devices do not support Ed25519; choose EC or RSA if iPhones, iPads or Macs are involved.

1. Open **CA certificates** in the sidebar and select **Request certificate**.
2. Leave **Issuing CA** empty. This makes it a self-signed root.
3. Choose the **Algorithm**, for example **EC**, and the **Key size**, for example 384.
4. Fill in the subject. **Country** is a code of two capital letters.
5. Set **Valid for**, for example **3650 days**.
6. Enter a **Comment**. This is the name shown in all lists.
7. Select **Request**.

![Request dialog filled in for a root CA](images/start-root-ca.en.png)

## Create the issuing CA

1. Select **Request certificate** again.
2. Under **Issuing CA**, choose the root you just created. The algorithm is now taken from the root.
3. Leave **Allow sub-CAs** off, since this CA only has to sign SSL certificates.
4. Fill in the subject with a different common name. Set a validity shorter than that of the root, for example **1825 days**; a CA cannot outlive the one that signs it.
5. Enter a **Comment** and select **Request**.

![Request dialog filled in for an issuing CA below the root](images/start-issuing-ca.en.png)

More about both steps: [CA certificates](CA-Certificates).

## Bind a user

A user can only request certificates from CAs they are bound to. The account must exist already; a superadmin creates it under [Users](Users).

1. Open **CA binding** in the sidebar.
2. Choose the issuing CA on the left.
3. Switch to **Not bound** and search for the user.
4. Select **Bind**.

![CA binding page with a user who is not bound yet](images/start-binding.en.png)

You are bound to your own CAs already. To request the certificate yourself, skip this step. More: [CA binding](CA-Binding).

## Request a certificate

Now signed in as the user:

1. Open **SSL certificates** and select **Request certificate**.
2. Choose the **Issuing CA**.
3. Fill in the subject. Enter the host name as **Common name**.
4. Set **Valid for**, up to 365 days.
5. Under **Subject alternative names**, select **Add name** and enter the host name again. Add every other name or IP address the service is reached by. Browsers check only these names, not the common name.
6. Enter a **Comment** and select **Request**.

![Request dialog filled in for www.example.com](images/start-request.en.png)

More: [SSL certificates](SSL-Certificates).

## Export the certificate and key

1. In the list, select **Export** in the row of the certificate.
2. Select **Full chain** (1 in the picture). The file contains your certificate and the issuing CA.
3. Enter your **Account password** (2) and select **Export private key**.
4. Copy both files to the server and enter them in its configuration.

![Export dialog with Full chain and the password field marked](images/start-export.en.png)

For nginx:

```nginx
ssl_certificate     /etc/nginx/ssl/www.example.com.pem;
ssl_certificate_key /etc/nginx/ssl/www.example.com.key;
```

Keep the private key secret and do not send it by email or chat. Other servers and formats: [Export and install](Export-and-Install).

## Install the root on a device

Until a device trusts the root, it shows a warning for the certificate.

1. As the owner of the root, open **CA certificates** and select **Export** in the row of the root.
2. For computers and servers, select **Certificate** and pass the `.pem` file on. It contains no secret.
3. For an iPhone or iPad, scan the QR code with the camera and follow the three steps shown.

![Export dialog of the root CA with the QR code for Apple devices](images/start-export-root.en.png)

On Debian or Ubuntu, for example:

```bash
sudo cp example-root-ca.pem /usr/local/share/ca-certificates/example-root-ca.crt
sudo update-ca-certificates
```

The commands for Windows, macOS, Android, other Linux distributions, Firefox, Java and containers are in [Export and install](Export-and-Install).

Then open `https://www.example.com` on the device. The browser no longer shows a warning.
