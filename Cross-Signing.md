# Cross-signing

[中文](Cross-Signing-CN)

With cross-signing, devices that trust one root also accept certificates of another CA, without installing a new root or reissuing certificates. Admins can cross-sign the CAs they own, and ask other admins for theirs. Superadmins can cross-sign all CAs.

A **cross certificate** is an additional certificate for an existing CA, signed by a different CA. Name and key of the CA stay the same, so everything it has issued remains valid and can now be verified in two ways.

## When it helps

| Goal | CA that devices already trust (signs) | CA that devices should trust as well |
|---|---|---|
| Replace a root: devices without the new root accept certificates below it | Old root | New root |
| Keep existing certificates: devices with only the new root accept them | New root | Existing intermediate CA |

If you can install the new root on all devices, for example with device management, do that instead. It is simpler, and there is no chain to maintain.

This is the example on this page: `Example Root CA` replaces `Legacy Root 2020`. The certificate of `www.example.com` then has two chains.

```mermaid
flowchart BT
    L["www.example.com"] --> W["Web Issuing CA"]
    W -->|"default chain"| N["Example Root CA, self-signed"]
    W -->|"chain through cross-signing"| X["Example Root CA, cross certificate"]
    X --> O["Legacy Root 2020"]
    N --> DN["Devices with the new root"]
    O --> DO["Devices with the old root"]
```

## Who may do what

| Situation | Procedure |
|---|---|
| Both CAs are yours, or you are a superadmin | Sign immediately |
| One CA is yours | Send a request. The owner of the other CA or a superadmin approves it, then you sign |
| Neither is yours | Not possible |

Signing always needs your account password or a passkey. Either owner can later stop publishing the cross certificate or revoke it.

Both CAs must be in CertVault, enabled, valid and not revoked. CertVault also refuses the signing if the signing CA does not allow enough levels of CAs for those that exist below the other CA, if the CA is already issued by the chosen one, or if the signing CA is itself below the CA to be signed. The dialog shows the reason.

## Request and approval

In this example, alice owns `Example Root CA`, and bob owns `Legacy Root 2020`.

### Send the request

1. Open **Administration → Cross-signing** and choose **Cross-sign**.
2. Under **CA that devices already trust**, choose the CA that signs. The list also contains CAs of other admins, with their owner.
3. Under **CA that devices should trust as well**, choose the CA to be signed.
4. Read the sentence that says who will trust what. If the direction is wrong, choose **Swap**.
5. Set the **Validity**. The certificate never outlives either CA; the dialog shows the actual end date.
6. Write a **Note** for the owner and choose **Send request**. If no approval is needed, you enter your password here and choose **Sign** instead.

![Cross-sign a CA dialog: devices that trust Example Legacy Root 2020 will also trust certificates issued by Example Root CA](images/cross-request.en.png)

The request is now listed as **Waiting for approval**. You can cancel it until it is signed.

![Requests table with alice's request waiting for approval](images/cross-pending.en.png)

### Approve or reject it

The owner of the other CA sees a number next to **Cross-signing** in the menu. CertVault does not send an e-mail, so tell them.

![bob sees the request with buttons to approve and reject it; the menu shows the number 1](images/cross-inbox.en.png)

1. Choose **Approve** or **Reject** in the row.
2. Check the direction and the validity. After the signing, devices that trust your root accept everything the other CA issues.
3. Add a comment if you like, and confirm.

![Approve cross-signing dialog with requester, validity, note and comment](images/cross-approve.en.png)

An approval covers exactly these two CAs, this direction and this validity, and can be used once. Until then you can take it back with **Withdraw approval**; the request then counts as rejected.

### Sign

1. When the status is **Approved, to be signed**, choose **Sign** in the row.
2. Enter your account password or use a passkey, and choose **Sign**.

![Requests table with the approved request and the Sign button](images/cross-approved.en.png)

![Complete cross-signing dialog asking for the account password](images/cross-sign.en.png)

### States and deadlines

```mermaid
flowchart TD
    S(["Request sent"]) --> P["Waiting for approval, 30 days"]
    P -->|"other owner or superadmin approves"| A["Approved, to be signed, 7 days"]
    P -->|"rejected"| R["Rejected"]
    A -->|"approval withdrawn"| R
    A -->|"requester signs"| U["Signed"]
    P -->|"requester cancels"| C["Cancelled"]
    A -->|"requester cancels"| C
    P -->|"no answer in 30 days"| E["Expired"]
    A -->|"not signed in 7 days"| E
```

The 7 days start with the approval. After a request was rejected, cancelled or has expired, you can send a new one. There can be only one open request from you for the same two CAs and direction.

## Deploy the chain

Signing alone does not change anything on your servers. They have to send the cross certificate, because many clients do not fetch missing certificates themselves.

1. Open **Certificates → SSL certificates** and choose **Export** for the certificate.
2. Under **Root the devices trust**, choose the root. This field only appears if there is more than one valid chain.
3. Choose **Full chain** and install the file on the server, see [Export and install](Export-and-Install).

![Root the devices trust with the default root and the one through cross-signing](images/cross-anchor-options.en.png)

![Example Legacy Root 2020 chosen; the chain is shown below the field](images/cross-anchor.en.png)

While you replace a root, use the chain that ends at the **old** root. Devices with only the old root and devices with only the new one both accept it: the latter stop at the new root, which they know. When the new root is installed everywhere, export the default chain again.

Do not put several chains into one file. Some programs then fail, depending on the order.

You can check a chain with OpenSSL. `chain.pem` contains the CA certificates from the exported file, without the server certificate:

```shell
openssl verify -CAfile old-root.pem -untrusted chain.pem server.pem
openssl verify -CAfile new-root.pem -untrusted chain.pem server.pem
```

The choice of the root does not affect the Apple profile in the same dialog. It always installs the default chain.

## Manage a cross certificate

Open the details of either CA and choose the **Certificates** tab. The signed CA lists it as **Cross-signed by …**, the signing CA under **Cross certificates for other CAs**.

![Certificates tab of Example Root CA with the self-signed root and the cross certificate](images/cross-certificates.en.png)

### Publish or stop publishing

**Stop publishing** keeps the certificate valid, but new exports no longer offer it. Use it to phase out a cross-signing without breaking servers. **Publish** makes it available again.

The published certificates of a CA can be downloaded without signing in at `/pki/ca/{uuid}.p7c`, together with the one from its parent. This address is not written into certificates.

### Renew

Choose **Cross-sign** again with the same two CAs in the same direction, and confirm with **Sign again**. If only one CA is yours, this needs a new approval. The new certificate replaces the previous one in exports, and the previous one stays valid until it expires, so servers can be updated one at a time.

The [dashboard](Dashboard) shows cross-signings as dashed arrows between the CAs, and lists cross certificates in the expiry runway.

![Dashboard with the cross-signing in the trust constellation](images/cross-dashboard.en.png)

### Revoke

Revoking cannot be undone. Devices that rely on the cross certificate lose trust, while the CA itself keeps working for devices that trust its own root. First switch your servers to the default chain.

1. Choose **Revoke** in the row of the cross certificate.
2. Choose the **Reason** and confirm with **Revoke**.

![Revoking a cross certificate with a reason](images/cross-revoke.en.png)

The certificate is put on the revocation list of the CA that signed it. Many programs do not check these lists, see [Revocation](Revocation), so removing the cross certificate from the servers matters more.

If the key of a CA has leaked, the procedure depends on its type:

- **Intermediate CA:** revoke the CA itself. That includes its cross certificates.
- **Root:** it cannot be revoked. Revoke each of its cross certificates with the reason **CA compromise**, and remove the root from the devices.

## Ed25519 and Apple devices

iPhone, iPad and Mac do not support Ed25519 certificates. If one of the two CAs uses Ed25519, those devices cannot use the chain, and the dialog warns you. Cross-signing is still possible for other devices. A cross certificate does not help here, because the key of the CA stays the same. For Apple devices, create a CA with RSA or EC.
