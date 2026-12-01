=== Reza Bitcoin Banner Ad Manager ===
Contributors: rezaconsulting
Tags: banner ads, advertising, bitcoin, pay per click, monetization
Requires at least: 6.0
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 1.10.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Cookie-free, account-free banner ads paid in Bitcoin: watch-only address per banner, pay-per-click balances, empty slots when unfunded.

== Description ==

Turn your site into its own ad network — no ad broker, no accounts, no cookies, no KYC, no credit-card processor.

Reza Bitcoin Banner Ad Manager is a self-contained banner advertising system. Visitors who want to advertise upload a banner image, send a small Bitcoin payment to that banner's own address, and the banner starts rotating through the slots you have placed on your pages. Every click deducts a configurable dollar amount (default **$0.02**) from the banner's balance. When the balance runs out, the slot quietly shows nothing — no broken images, no begging.

**For the site owner**

* Paste a single snippet (or shortcode, or a widget) anywhere a banner should appear. The slot automatically picks the best-funded banner that fits that size.
* No private keys on your server. The plugin derives each banner's address **watch-only** from your extended public key (zpub/ypub), so advertisers pay your wallet directly and a compromise of the site can never move funds.
* Approve or reject each upload (optional, on by default).
* Everything is configurable: click price, allowed sizes, caps, human-visitor checks.

**For the advertiser**

* No account, no signup, no password — a management link is the whole identity. It lets them top up, edit the destination link, and watch the balance.
* Pay with Bitcoin, or with their crypto or fiat of choice through the optional swap widget.
* One payment address per banner, so a payment always lands on the right banner.

**The anti-fraud layer**

The plugin is paranoid by default because that is how the site owner stays safe:

* A click is only billed after the visitor's actions look human: the banner was actually on screen for a moment, the click was a real navigation (not a script), and it carries a gesture marker.
* De-duplication without cookies — an HMAC of IP + user agent + banner + day, so a refresh or an incognito tab cannot farm clicks.
* Caps: per visitor per day, per IP per hour/day, and an optional per-banner daily budget.
* A rate brake pauses billing above a suspicious click-through rate.
* Payments are checked against the public mempool and credited as soon as they appear; unconfirmed payments that vanish from the network are removed on a later check.

**Privacy by design**

* No cookies are set anywhere in the flow — not for impressions, clicks, or management.
* The plugin talks only to well-known services: mempool.space for price and payment confirmation, an optional QR-code service, and the optional swap-widget provider you configure. See *What data is sent where* in the FAQ.
* It does not mine cryptocurrency, does not use visitors' CPUs, and has no tracker pixels.

**Developer friendly**

* Source on GitHub: `https://github.com/nima1981/wp-reza-bitcoin-banner-ad-manager`
* GPL v2 or later, plain readable PHP, WordPress coding conventions, text domain `dwads`.

= Requirements =

* PHP 7.4+ with either the **GMP** or **BCMath** extension (secp256k1 maths) and **RIPEMD160** (address hashing).
* GD or Imagick to re-encode uploaded images (this also strips EXIF and embedded payloads).
* Working WP-Cron or a real cron job (payment checks run every 5 minutes).
* The REST API enabled (the placement snippet fetches a banner from `/wp-json/dwads/v1/serve`).

The plugin warns you on the Plugins screen if a requirement is missing.

== Installation ==

1. Upload the `reza-bitcoin-banner-ad-manager` folder to `/wp-content/plugins/`, or install from **Plugins → Add New**.
2. Activate the plugin.
3. Go to **Settings → Reza Bitcoin Banner Ad Manager** and paste your account key — an extended **public** key (`zpub` or `ypub`) from your Bitcoin wallet. This is a watch-only key; the plugin never stores or needs a private key.
4. Check *Verify before you rely on it* in Settings to confirm the plugin derives the same address your wallet expects for the next unused receiving address.
5. Create a page with the `[dwads_upload]` shortcode — that is where advertisers upload and fund banners.
6. Place ads: use the **Reza Bitcoin Banner Ad Manager** widget, the `[dwads slot="300x250"]` shortcode, or the snippet shown in Settings → Placement. Unfunded slots render nothing.
7. Wait for a payment to appear (checks run every 5 minutes) and approve the banner if approval is required.

For the full setup walkthrough, wallet recommendations, and the "one wallet, one job" hygiene notes, see the README in the plugin folder.

== Frequently Asked Questions ==

= Do I need to give the plugin my private key? =

No — never. You paste only an extended **public** key (zpub/ypub). The plugin derives each banner's address from it, watch-only. A compromised server cannot spend anything; advertisers pay straight to your wallet.

= What does an advertiser need to do? =

Upload an image, send a small Bitcoin payment to the banner's own address (a QR code and a swap widget are provided), then paste the destination link. A management link is issued that lets them top up and edit later. No account, no cookies, no KYC.

= How is a click billed? =

Every click on a banner deducts the configured price (default $0.02) from the banner's balance, in sats, using the live BTC price. A banner is never billed more than once for the same visitor/day, and it can never go negative.

= What happens when a balance runs out? =

The slot simply stops showing that banner. If no banner is funded for a slot size, the slot renders nothing — no placeholder, no broken image.

= Why do some clicks not count? =

The plugin is deliberately strict. A click only bills after the banner was actually visible on screen, the click looks like a real navigation with a gesture, and it is not a duplicate for that visitor/day. Caps and the click-rate brake can also pause billing for a banner. Erring on the side of dropping a click is a deliberate trade-off to protect the site owner from bots.

= What data is sent where? =

* **mempool.space** — the plugin asks the public API for the current BTC/USD price and to check the status of payments to the banners' addresses. The site's home URL is sent in the User-Agent header, and only public chain data for the watch-only addresses it derives is read (no private keys ever leave the server). This is the core payment-confirmation service the plugin runs on: without it a banner's balance could not be checked, so it is always active and is required for the plugin to function. mempool.space is a third-party service with its own terms and privacy policy:
  - Terms of Service: https://mempool.space/terms
  - Privacy Policy: https://mempool.space/privacy
  - The plugin sends: the site's home URL (in the User-Agent), the banner's public payment address, and periodic requests to that address's public mempool data. No visitor browsing data, cookies, or personally identifying information is sent.
* **QR code service** (configurable, optional, off by default — `api.qrserver.com`) — generates the payment QR image shown to advertisers when the site owner enables external top-up services.
* **Swap widget** (optional, off by default) — if you enable it, the provider's widget URL renders in the advertiser's payment area so they can pay in other coins or fiat; the provider's own page handles the conversion and has its own terms and privacy policy (e.g. ChangeNOW: https://changenow.io/terms-of-use, https://changenow.io/privacy-policy).

The swap widget and QR image share a visitor's IP address and the banner's payment address with those providers, so they are **opt-in only** (Settings → Top-up page → “Load external top-up services”, off by default). No cookies are set. Impression/click data stays in your own database. No data is ever sold.

= Can I turn the credit line off? =

Yes. The "Powered by Reza Bitcoin Banner Ad Manager" credit on the plugin's own pages is off by default and fully optional (Settings → General → *Show a small credit line on the plugin's own pages*).

= Does this mine cryptocurrency? =

No. It is an advertising system. It never uses visitors' CPU, has no mining code, and requires no third-party accounts.

== Screenshots ==

1. A live 970×250 billboard placement at the top of a page, with the ad label and the "Advertise here" link.
2. The advertiser upload page: drop one or many banner images, and each gets its own set of fields.
3. Mobile view — the same slots reflow to phone-sized banners automatically.

== Changelog ==

= 1.10.0 =
* Renamed from “Crypto Banner Ads” to “Reza Bitcoin Banner Ad Manager” so the plugin name is distinctive and not a generic description.
* Admin menu label shortened to “Reza Ads”; page headings and credit line use the full new name.
* Version, plugin header, readme and changelog updated to the new name and version 1.10.0.

= 1.9.9 =
* The swap widget field now shows the provider URL on upgraded installs, and saving once migrates a pre-1.9.7 stored iframe embed to a plain URL in the database.

= 1.9.8 =
* Upgrade compatibility: the swap widget setting now also accepts a stored pre-1.9.7 iframe embed, extracting the src URL so existing installs show and render a clean URL after upgrading.
* WordPress.org scan clean-up: zip excludes hidden files, and the swap-widget connector script on the standalone management page is printed via wp_print_scripts from registered handles instead of a raw script tag.

= 1.9.7 =
* The swap widget now takes a provider widget URL instead of a pasted embed; the plugin builds the iframe and loads the connector script from a fixed, whitelisted URL (no arbitrary markup).
* External top-up services (swap widget and QR image) are now opt-in and off by default, under Settings → Top-up page → “Load external top-up services”.
* Security hardening: sanitized server-input reads and made the fund link's site setting the master switch so a public request cannot force a banner's management URL when it is disabled.
* New “External services” FAQ section with mempool.space and ChangeNOW terms/privacy links.

= 1.9.6 =
* Diagnostics now measure the same-site Referer instead of trusting it. A click refused by the viewability or gesture check while a Referer from your own site was present is logged with a reason ending in `_ref` (`not_seen_ref`, `no_gesture_ref`) and still not billed. The Diagnostics screen shows, for the last 24 hours, how many such clicks occurred against how many were charged, so the decision to accept the signal can be made on evidence.

= 1.9.5 =
* Superseded by 1.9.6 before release: the same-site Referer was briefly treated as proof of a human click. It is now measured first.

= 1.9.4 =
* A same-site Referer now counts as proof of a human click, alongside the pointer/key marker. Browsers where the marker does not ride along (extensions, in-app browsers, unusual event order) were having real clicks dropped as not_seen or no_gesture; a page-referral from your own site is now enough to bill.

= 1.9.4 =
* The invisible decoy flag now lasts one day by default (configurable under Settings → Anti-fraud → Decoy flag lifetime), instead of 30 days — shared addresses (VPNs, carriers) no longer lose a month of billing for one machine's mistake.
* A click that carries a real gesture (pointer, key or context menu on the creative) is billed even if the viewability beacon was lost to an ad blocker or a flaky connection — a machine cannot produce a gesture.
* Middle-clicks (auxclick, open in new tab) now count as gestures.

= 1.9.3 =
* Text domain aligned with the plugin slug; SQL queries use $wpdb->prefix directly; scripts moved to wp_add_inline_script; Plugin Check cleanup.

= 1.9.2 =
* The "Powered by" credit line on the plugin's own pages is now opt-in (off by default), matching the directory guideline that credits must default to not showing. Existing sites keep their saved choice.

= 1.9.1 =
* "Maximum banners per upload" now saves exactly what you enter (the old hidden ceiling of 20 is gone; 200 is a sanity bound).
* The real ceiling is PHP's `max_file_uploads`; the field description quotes it, the drop box names the number in force, and an upload arriving at the ceiling reports the truncation instead of silently dropping banners.

= 1.9.0 =
* Drop box on the upload page: drop one or many images, each becomes its own set of fields, grouped by size, with the detected size shown on each row.

= 1.8.8 =
* "Advertise here" and "Fund this banner" links can open in a new tab.

= 1.8.7 =
* Removed the "private" framing from the management-link copy.

= 1.8.6 =
* Every outgoing email is editable (Settings → Email copy) — upload confirmation, approved, rejected, re-sent link, and the admin notice.

= 1.8.5 =
* The per-banner daily cap is now opt-in (default 0 = off). Caps stop billing, never serving.

= 1.8.4 =
* Every cap now honours 0 = disabled (the 1.8.x clamps that silently made 0 become 1 are gone).

= 1.8.0 =
* No free clicks: a click is billed even when the balance cannot cover it, so a dust balance stops serving instead of giving away impressions.

= 1.7.0 =
* One swap-provider field: paste the provider's widget URL and it renders with the banner's address substituted. The plugin builds the iframe and loads the connector script from a fixed, whitelisted URL — no arbitrary markup. Opt-in via “Load external top-up services”.

= 1.6.0 =
* Swap-widget consolidation and settings cleanup.

= 1.5.0 =
* Human-visitor checks for impressions and clicks: on-screen visibility, dwell time, navigation gesture, de-dup without cookies.

= 1.4.0 =
* Impression counting (viewable impressions, once per visitor per window).

= 1.3.0 =
* Responsive slots: one size per viewport from a single slot. Mobile and dark-mode styles.

= 1.2.0 =
* Allowed-sizes whitelist, near-miss auto-fit with an 8% crop limit, size guidance on the upload page.

= 1.1.0 =
* Admin approval, advertiser self-service management page, wallet page with QR and fund link.

= 1.0.0 =
* First release: watch-only derivation, one address per banner, pay-per-click balances, placement snippet.

== Upgrade Notice ==

= 1.9.2 =
Credit line is now opt-in on new installs; no action needed if you already made your choice.

= 1.9.1 =
If you were limited to 20 banners per upload, re-enter your desired number and save — it now sticks.

= 1.9.0 =
The upload page now accepts multiple dropped files in one go, grouped by size.
