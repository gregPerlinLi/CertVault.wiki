# CA binding

[中文](CA-Binding-CN)

A binding allows a user to request certificates from a CA. Admins manage the bindings of the CAs they own, superadmins those of all CAs. Users do not see this page.

## What a binding allows

| Role of the bound person | Effect |
|---|---|
| User | Sees the CA, can export its certificate, and can request and renew their own SSL certificates with it |
| Admin | The same. In addition, they can **see and manage all SSL certificates of this CA**, including those of other people: export the private key, renew, revoke and delete. If the CA allows sub-CAs, they can create CAs below it |
| Superadmin | May use every CA anyway. The binding makes the CA appear in the list when requesting a certificate |

Bind other admins only if they should have this access. A binding never gives access to the private key of the CA itself.

Whoever creates or imports a CA is bound to it automatically.

## The page

Open **Administration → CA binding**.

![CA binding page with the CA list on the left and the users of the chosen CA on the right](images/bind-overview.en.png)

1. Search for a CA by name or owner.
2. The chosen CA. Its users are shown on the right.
3. Switch between users who are **Bound** and **Not bound**. The numbers follow the search and the role filter.
4. Search for a user by username, display name or e-mail. The filter to the left limits the list to one role.
5. Select all users on this page.

A CA that is disabled, expired or revoked is marked in the list. You can still change its bindings; they take effect once the CA can issue again.

## Bind or unbind one person

1. Choose the CA.
2. Open **Not bound** to add someone, or **Bound** to remove someone.
3. Choose **Bind** or **Unbind** in the row.

The change takes effect immediately, without a question. The row stays where it is, and its button becomes **Undo**. Undo is available until the list is loaded again, for example when you search, change the page or open the other side. After that, make the opposite change on the other side.

![David Li was just unbound; the row shows Unbound and an Undo button](images/bind-undo.en.png)

## Change several people at once

1. Open **Bound** or **Not bound**.
2. Tick the users, or use **Select this page**. The selection is kept when you change the page or search again, so check the number shown.
3. Choose **Bind** or **Unbind** in the bar above the list.
4. When unbinding, confirm the question.

![Two users selected, with Clear and Unbind in the bar above the list](images/bind-bulk.en.png)

![Question before unbinding two users from Web Issuing CA](images/bind-confirm.en.png)

There is no undo for this. A bulk change is applied completely or not at all.

## Find someone on either side

The search covers the side you are on, but the numbers of both sides are updated. If someone is not on this side, the page offers a button such as **Show 1 not bound** that opens the other side with the same search.

## Link to a CA

The address contains the chosen CA, for example `https://certvault.example.com/dashboard/binding?ca=<ca-uuid>`. You can bookmark it or send it to another admin. It opens only if that person may manage the CA; otherwise the page shows their own CAs.

## On a phone

On narrow screens the page first shows the CA list. Tap a CA to open its users, and use the arrow at the top to return.

![CA list on a phone](images/bind-phone-list.en.png)

![Users of a CA on a phone](images/bind-phone-users.en.png)

## What unbinding does to existing certificates

Unbinding does not revoke or delete anything. Certificates that were already issued remain valid until they expire.

| Action of the unbound user on their own certificates | Possible |
|---|---|
| View and export, including private key and chain | Yes |
| Revoke, delete, edit the comment | Yes |
| Renew | No, `The CA is not yours.` |
| Request new certificates from this CA | No |

An unbound admin also loses access to the certificates of other people from this CA. CAs they created below it stay theirs.

If certificates of someone who left should stop working, revoke them as described in [Revocation](Revocation). If they only need to be renewed later, bind the person again or let the owner of the CA issue replacements.
