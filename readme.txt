=== VietQR ===
Contributors: thichvivu, huuhao1999, diepmagik
Tags: vietqr, deeplink, qr code, bank transfer, woocommerce
Requires at least: 6.2
Tested up to: 7.1
Stable tag: 4.0.1
Version: 4.0.1
Requires PHP: 7.4
License: GPLv3
License URI: https://www.gnu.org/licenses/gpl-3.0.html

One tap to pay: VietQR deeplinks open the customer's banking app with the amount and memo filled in. Plus QR codes for 48 banks & e-wallets.

== Description ==

**One tap to pay. The banking app opens with the account, amount and transfer memo already filled in.**

VietQR brings **VietQR Deeplinks** to WooCommerce. On a phone, your customer taps their bank on the payment page and the banking app opens straight to a ready-made transfer: MB Bank, VietinBank iPay, BIDV SmartBanking, ACB ONE, OCB OMNI and more. They check the details and confirm. No typing account numbers, no forgotten order memo, no switching between screenshots and apps.

On a computer, or with any other banking app, customers simply scan the VietQR code: the bank QR standard by NAPAS, accepted by **48 banks and e-wallets in Vietnam** including Vietcombank, VietinBank, BIDV, Agribank, Techcombank, MB, ACB, VPBank, TPBank, MoMo and ZaloPay.

= Why shop owners use VietQR =

* **More completed orders** – paying takes a tap or a scan instead of copying four fields by hand.
* **Easy reconciliation** – every transfer carries a memo built from your prefix and the order number (for example `SHOP1024`).
* **Fewer support messages** – the amount and memo are pre-filled, so customers do not send the wrong amount or forget the memo.
* **Free** – no fees, no account to create; money goes straight to your bank account.

= How it works =

1. Enter your bank and account number in WooCommerce > Settings > Payments > VietQR.
2. Customers choose "Bank transfer (scan QR code)" at checkout. The order is put on hold.
3. On the order received page they tap their banking app (phone) or scan the QR code (computer), and confirm the transfer.
4. You receive the money with the order number in the memo and complete the order.

= Features =

**Payment page**

* "Open banking app" buttons on phones, with an **Auto-fill** tag on apps that pre-fill the transfer (Android and iOS lists kept up to date from VietQR.io)
* VietQR code with a "Save QR image" button (share sheet on phones, download on computers)
* Copy buttons for the account number, amount and memo
* Responsive card designed for phones first, matching the WordPress look and your theme's button colours
* Customers can open the payment details again from My account > View order while the order is unpaid

**Checkout**

* Works with both the classic checkout and the WooCommerce Checkout block
* Shows a few popular banks and a "+N other banks & e-wallets" tile instead of a wall of logos
* Only offered when the store currency is VND

**Emails**

* QR code and bank transfer details in the order email, in HTML and plain text
* Tested for compatibility with common email clients

**Built to fit in**

* CSS and JavaScript are isolated (prefixed classes, no global scripts) so they do not clash with your theme or other plugins
* Keeps working when VietQR.io is unreachable: the last known and bundled bank lists are used
* Compatible with WooCommerce High-Performance Order Storage (HPOS) and multisite
* Translation ready, Vietnamese included

**For developers**

* Override `templates/bank-details.php`, `templates/emails/bank-details.php` and `templates/plain/bank-details.php` from `yourtheme/vietqr/`
* Filters: `vietqr_featured_bank_bins`, `vietqr_deeplink_apps`, `vietqr_deeplink_visible_apps`, `vietqr_supported_currencies`, `woocommerce_vietqr_account_fields`
* Theme colours can be adjusted with the `--vietqr-*` CSS variables

QR codes and deeplinks are provided by [VietQR.IO](https://www.vietqr.io).

== External services ==

This plugin connects to the following services operated by VietQR.io (https://www.vietqr.io):

* `api.vietqr.io` – downloads the list of supported banks (at most once per hour). Data sent: the site URL.
* `img.vietqr.io` – renders the QR code image shown on the order received page and in emails. Data sent: bank code, account number, account name, amount and transfer memo of the order.
* `api.vietqr.io/v2/android-app-deeplinks` and `api.vietqr.io/v2/ios-app-deeplinks` – list of banking apps that support deeplinks (at most twice per day). No order data is sent.
* `dl.vietqr.io` – only when a customer taps an "Open banking app" button. Data sent: bank code, account number, account name, amount, transfer memo and the order received page URL to return to.
* `cdn.vietqr.io` – bank and app logos shown at checkout and on the payment page (a few app logos may be served by the app stores, e.g. `play-lh.googleusercontent.com`).

Terms of service and privacy policy: https://www.vietqr.io

== Frequently Asked Questions ==

= Is it free? =

Yes. The plugin, the QR codes and the deeplinks are free. Money is transferred directly from your customer's bank account to yours; VietQR does not hold or touch it.

= Which banking apps open with the details filled in? =

Apps marked "Auto-fill" on the payment page (currently MB Bank, VietinBank iPay, BIDV SmartBanking, ACB ONE and OCB OMNI). The list comes from VietQR.io and grows as banks add support. Other apps still open, and the customer scans the saved QR code inside the app.

= Which currencies are supported? =

VietQR codes are in Vietnamese dong, so the payment method is only shown when the store currency is VND. Developers can change this with the `vietqr_supported_currencies` filter.

= Can I choose which bank logos are shown at checkout? =

The checkout shows a few well known banks and a "+N other banks & e-wallets" tile. Use the `vietqr_featured_bank_bins` filter to return your own list of bank BIN codes.

= How do the "Open banking app" buttons work? =

On a phone, the payment page shows the banking apps that support VietQR deeplinks. Tapping one opens the app with the payment details filled in; the customer only confirms the transfer. On a computer the customer scans the QR code instead. The buttons can be turned off in the settings, and developers can change the list with the `vietqr_deeplink_apps` filter.

= Does the plugin confirm payments automatically? =

No. Orders are put on hold until you confirm the transfer. The transfer memo contains the order number so it is easy to match.

== Screenshots ==

1. On a phone: bank transfer details with copy buttons, and "Open banking app" buttons. Apps tagged "Auto-fill" open with the account, amount and memo filled in
2. On a phone: the VietQR code and the "Save QR image" button
3. On a computer: the QR code next to the bank transfer details
4. At checkout: VietQR with popular banks and a "+N other banks & e-wallets" tile
5. Settings: your bank, account and the deeplink option
6. Order email: QR code and bank transfer details
7. The complete order email sent to the customer

== Changelog ==

= 4.0.1 =
* New plugin page: cover, description and screenshots showing VietQR deeplinks

= 4.0.0 =
* New: "Open banking app" buttons on mobile using VietQR deeplinks, with the account, amount and memo filled in (can be turned off in the settings)
* New payment card design: responsive on mobile, matches the WordPress 7 look, copy buttons and a clear transfer memo
* QR code uses the new VietQR "payos" template
* CSS and JavaScript are isolated: every class is prefixed with vietqr, no IDs, no global JavaScript, styles hold up against theme rules for buttons, images and lists
* Customers can see the QR code again from My account > View order while the order is awaiting payment
* "Save QR image" really saves the image: share sheet on mobile, file download on desktop
* Separate HTML and plain-text email templates; plain-text emails no longer contain HTML
* Works when WooCommerce is network-activated on multisite
* Uses selectWoo bundled with WooCommerce instead of an outdated Select2 copy
* Removed the Developer ID setting and its connection to vietqr.devgioi.com
* Breaking: templates/bank-details.php and the CSS class names changed. Themes that override the template or style the old classes (list-bank, #qrcode, #downloadQR...) need to be updated

= 3.8.0 =
* Checkout shows a few popular banks and a "+N other banks & e-wallets" tile instead of every bank logo
* Payment method is only offered when the store currency is VND
* Amount on the order received page and emails is formatted with the store currency
* QR and bank details moved to an overridable template (yourtheme/vietqr/bank-details.php)
* Checkout block script rebuilt with @wordpress/scripts, smaller and compatible with older WordPress versions
* All strings use the vietqr text domain, updated Vietnamese translation
* Readme rewritten in English, requires WordPress 6.2 and PHP 7.4

= 3.7.0 =
* Checkout keeps working when the VietQR server does not respond: the last known or bundled bank list is used
* Faster bank list loading, no API call on every page load
* QR code is correct for account names with Vietnamese accents or special characters
* Payment method is enabled by default on new installs
* Compatible with WooCommerce High-Performance Order Storage (HPOS)
* Safer output escaping

= 3.6.0 =
* Tested with WordPress 7.1 and WooCommerce 11.2
* Cleaner release package without internal files

= 3.5.0 =
* Support for the new WooCommerce Checkout block

= 2.1.1 =
* Spelling fixes

= 2.1 =
* Support 20 more banks

= 1.7 =
* Compatibility fixes for some themes

= 1.5 =
* Fixed display of QR codes in emails

= 1.4 =
* Cache API calls to improve performance

= 1.3 =
* Improve performance

= 1.2 =
* Show a button to download the QR code on mobile

= 1.0.0 =
* First version
* Support 50 Vietnamese banks
