=== HDWebmobile Simple Subscriptions ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: subscriptions, recurring payments, recurring orders, membership, subscription box
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Sell recurring subscription products: renewal orders are created on schedule through Action Scheduler, and no card data is ever stored on your site.

== Description ==

HDWebmobile Simple Subscriptions lets a merchant mark any simple product as a recurring subscription (renews every N days, weeks, months, or years). When a customer's order for that product is paid, a subscription record is created; from then on, a scheduled job automatically generates a new order at each renewal and emails the customer a link to pay it. Customers manage their own subscriptions (view status, cancel) from a new "Subscriptions" tab in My Account.

= Key Features =
* Mark any simple product as a subscription with a configurable interval (every N days/weeks/months/years)
* Automatic subscription creation when a qualifying order is paid
* A daily scheduled job (via WooCommerce's own Action Scheduler) creates renewal orders and emails customers a pay-now link
* "Subscriptions" tab in My Account: customers see status and next renewal date, and can cancel any time
* Admin subscriptions list under WooCommerce > HDWebmobile, with manual cancel/reactivate for customer service

= Technical & Security Highlights =
* **Simple, structured data.** Renewal interval, next date and status are stored as plain values.
* **Renewals are normal WooCommerce orders,** created through the WooCommerce order API.
* **No stored card details.** Renewals don't charge automatically: the customer gets an email with a secure link to pay.
* **One renewal per cycle,** even if the scheduled job runs twice.
* **Block and classic Checkout.** Subscriptions are bought through the normal checkout and renewals are normal WooCommerce orders, whichever Checkout you use.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* Renewals are not auto-charged -- the customer receives an email with a link and pays each renewal order manually, since this plugin deliberately never stores payment card/token data
* Only logged-in customers can hold a subscription -- guest checkouts don't create one, since there's no account to attach it to
* Simple products only in this version (no subscription variations)

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-simple-subscriptions/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-simple-subscriptions/) first so it can be fixed.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-simple-subscriptions` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Edit any simple product, check "Subscription" in the General tab, and set how often it renews.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. Subscriptions are bought through the normal checkout and renewals are normal WooCommerce orders, whichever Checkout you use.

= Will it work with my theme? =
It uses WooCommerce's My Account area and order emails, which every WooCommerce-compatible theme supports, classic or block.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Mark a product as a subscription =
Edit the product, go to the General tab, check "Subscription", and set "Renews every" (e.g. 1 Month).

= 2. Customers subscribe automatically =
As soon as a customer's order containing that product reaches Processing or Completed, a subscription is created for their account -- nothing else to configure.

= 3. Renewals happen on schedule =
Each day, any subscription due for renewal gets a new order created automatically, and the customer receives an email with a link to pay it.

= 4. Customers manage their own subscriptions =
"Subscriptions" appears in the My Account menu, showing status and next renewal date, with a Cancel button.

= 5. Customer service =
Under WooCommerce > HDWebmobile > Subscriptions, an admin can view every subscription and manually cancel or reactivate one.

== Screenshots ==

1. The "Subscription" fields on the product edit screen.
2. The "Subscriptions" tab in My Account.
3. The admin subscriptions list under WooCommerce > HDWebmobile.

== Changelog ==

= 1.0.0 =
* Initial release: subscription products with configurable renewal interval, automatic subscription creation on paid orders, scheduled renewal-order generation with idempotent compare-and-swap advancing, My Account subscriptions tab, admin subscriptions list with manual cancel/reactivate.
