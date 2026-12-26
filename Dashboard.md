# Dashboard

[中文](Dashboard-CN)

The dashboard shows how your CAs and certificates are connected, and which of them expire soon. Every signed-in user has it; the content depends on the role.

![Dashboard of an admin with five numbered areas](images/dash-overview.en.png)

1. Totals
2. Trust constellation
3. Expiry runway
4. Quick actions
5. Recent sign-ins

**Refresh** at the top right loads everything again.

## Totals

Tiles with a link open the matching page.

| Tile | Shown to | Counts |
| --- | --- | --- |
| CAs available to you | Everyone | CAs you are bound to, including disabled ones |
| Your SSL certificates | Everyone | Certificates you own |
| CAs you issued | Admins, superadmins | CAs you own |
| Users | Admins, superadmins | All accounts |
| All CA certificates | Superadmins | All CAs, no link |
| All SSL certificates | Superadmins | All SSL certificates, no link |

## Trust constellation

The map shows each CA and certificate as a star. Roots are on the left, certificates on the right, and lines connect each star to the CA that issued it.

![Trust constellation with one certificate highlighted](images/dash-sky-focus.en.png)

### Symbols

| Symbol | Meaning |
| --- | --- |
| Circle with a ring | Root CA |
| Circle | Intermediate CA that has other CAs below it |
| Diamond | Leaf CA: an intermediate CA without CAs below it |
| Small dot | SSL certificate |
| Hollow circle | CA of another admin, shown only because it is cross-signed with one of yours |

### Colours and brightness

| Appearance | Meaning |
| --- | --- |
| Light | Healthy. A star fades as its remaining lifetime gets shorter; dots of certificates also shrink |
| Orange with a pulsing dashed ring | Expires within 30 days. It pulses faster the closer the end is |
| Grey | Expired, not yet valid, or a disabled CA |

Revoked SSL certificates have no colour of their own here. Look at the status in the [SSL certificate list](SSL-Certificates) instead.

### Lines

| Line | Meaning |
| --- | --- |
| Thin solid line | The CA on the left issued the star on the right |
| Faint dotted line | The same, but the star on the right is expired or disabled |
| Dashed arrow | [Cross-signing](Cross-Signing): the arrow points from the signing CA to the CA it vouches for |

### Using the map

- Move the mouse over a star to see its name, type, state and remaining days below the map. Its line is highlighted.
- Select a star to open its details. CAs of other admins only show their name and owner.
- With the keyboard, move between stars with Tab and open one with Enter or Space.
- Select **Cross-signing** in the legend to hide or show the dashed arrows.

The map draws up to 100 CAs and 100 certificates. If there are more, a note below it says so.

## Expiry runway

![Expiry runway with five certificates that expire within 90 days](images/dash-runway.en.png)

The bar covers the next 90 days, with one mark per CA, SSL certificate or cross certificate that ends in this time. Marks in the first 30 days are orange. The list below shows the eight most urgent entries, including those that expired in the last 30 days.

- Select a name to see the details.
- Select the arrows on the right to renew. Users can renew SSL certificates only; admins also CAs and cross certificates.

> **Note:** The runway uses the same 100 CAs and 100 certificates as the map, and these are the ones that expire last. If you can see more than 100 certificates, check those about to expire in the [SSL certificate list](SSL-Certificates) with the status filter **Expiring**.

## Quick actions

| Action | Shown to |
| --- | --- |
| Request SSL certificate | Everyone |
| Request CA certificate, Import CA, Bind users to a CA, Manage users | Admins, superadmins |
| API tokens, Edit profile | Everyone |

## Recent sign-ins

Your last five sign-ins, with browser, system, IP address and region. **This device** marks the current session, **Online** other active ones. **All sessions** opens the [Security page](My-Account), where you can end sessions you do not recognize.

## Differences by role

![Dashboard of a user without admin rights](images/dash-user.en.png)

- **User:** two totals. The map shows bound CAs and your own certificates. The root is missing unless you are bound to it.
- **Admin:** four totals. The map shows your CAs and all certificates you can manage, including those other users requested from your CAs.
- **Superadmin:** six totals. The map covers the whole platform.

## Header

![Header with four numbered controls](images/dash-header.en.png)

1. Switches the sidebar between pinned and floating.
2. Changes the theme: follow system, light, dark. The icon shows the current choice.
3. Switches between English and Chinese.
4. Account menu with **Profile**, **Security**, **API & integrations** and **Sign out**.

Theme, language and sidebar mode are remembered in this browser, not in your account.

## Sidebar

The sidebar lists the pages available to your role. The link **API docs** at the bottom opens the interactive [REST API](REST-API) description.

On wide windows it has two modes:

- **Pinned:** always visible beside the page.
- **Floating:** a narrow strip of icons that leaves more room for the page.

![Floating sidebar as a narrow strip of icons](images/dash-rail.en.png)

In floating mode, rest the mouse on the strip and the full sidebar opens over the page. It closes when the mouse leaves. It also opens when you reach it with the Tab key; Esc closes it. Selecting an icon opens the page directly. To pin it again, use the pin at the top right of the open sidebar, or the button in the header.

![Floating sidebar opened over the page, with the pin button](images/dash-rail-open.en.png)

## On phones

In narrow windows the sidebar is hidden. Open it with the menu button at the top left.

On phones the constellation runs from top to bottom, with the roots at the top. Tapping a star opens its details.

![Dashboard on a phone](images/dash-phone.en.png)

![Navigation opened on a phone](images/dash-phone-menu.en.png)
