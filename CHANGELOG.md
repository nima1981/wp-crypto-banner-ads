# Changelog

## 1.10.1
- **WordPress.org review compliance (round 1).** Credit line is now strictly opt-in: the setting default and the runtime fallback are both off, and a one-time upgrade migration turns it off for sites that never explicitly stored the option. The management "Check for payment now" refresh now requires a per-banner nonce (previously token-authenticated only). The QR image template is validated as a real URL with `{ADDRESS}` allowed once, rejecting markup/scripts/control chars. Admin Top-up page copy now states clearly that mempool.space payment checks are always active (required, governed by mempool.space's own terms/privacy) while the widget/QR providers remain opt-in. readme "What data is sent where?" now links directly to mempool.space Terms of Service and Privacy Policy.

## 1.10.0

## 1.10.0
- **Renamed “Crypto Banner Ads” → “Reza Bitcoin Banner Ad Manager”** so the plugin name is distinctive rather than a generic description (WordPress.org review requirement). Plugin header, readme title, admin page headings, credit line and LICENSE updated. Admin menu label shortened to “Reza Ads”. Internal identifiers (class prefixes, DB/option prefixes, `@package` tags) intentionally unchanged — no data migration.

## 1.9.9
- **Swap widget field shows a URL on upgraded installs.** The settings field is
  rendered through a dedicated value-aware helper that displays the normalized
  widget URL (extracted from a pre-1.9.7 iframe embed if one is stored) instead
  of the raw option; saving once also migrates a legacy iframe value to a plain
  URL in the database.

## 1.9.8
- **Upgrade compatibility for existing installs.** The swap widget setting
  previously stored the provider's full iframe embed. 1.9.7 moved to a bare
  widget URL, which left existing installs showing the old iframe in the field.
  1.9.8 reads a stored iframe/script tag and extracts the src URL, so a site
  that upgraded from an earlier version shows and renders a clean URL with no
  markup. The admin field also displays the URL directly regardless of the
  external-services opt-in toggle.
- **WordPress.org scan clean-up.** The 1.9.7 zip excluded hidden files
  (`.gitignore`) that the directory scan rejects, and the swap-widget
  connector script on the standalone management page now prints through
  `wp_print_scripts()` from registered handles instead of a raw `<script>`
  tag, satisfying the NonEnqueuedScript check.

## 1.9.7
- **Swap widget now takes a URL, not a pasted embed.** The setting holds the
  provider's widget URL (the iframe src); the plugin builds the iframe itself
  and loads the provider's connector script from a fixed, whitelisted URL via
  `wp_enqueue_script()`. No arbitrary script or markup is accepted or rendered,
  per the WordPress.org Plugins Directory guidelines.
- **External top-up services are opt-in.** The swap widget and the QR image load
  from third-party providers (ChangeNOW, QR Server) that see a visitor's IP and
  the banner address, so they are off by default and only render after the site
  owner enables **Settings → Top-up page → “Load external top-up services”**.
- **Security hardening.** Sanitized the `$_SERVER` reads (Sec-Fetch headers,
  User-Agent) and made the fund link's site setting the master switch, so a
  public request can no longer force a banner's management URL when the site
  owner has disabled the fund link.
- **Docs.** Added an “External services” section to readme.txt and README.md
  with mempool.space and ChangeNOW terms/privacy links.

## 1.9.6
- **The same-site Referer is now measured, not trusted.** 1.9.5 briefly let it
  satisfy the viewability and gesture gates. That is reverted: billing
  behaviour is identical to 1.9.4, and a click refused by either gate while a
  Referer from this site was present is logged as `not_seen_ref` or
  `no_gesture_ref` instead. Nothing about those clicks is charged.
- **Diagnostics shows the measurement.** Above "Recent clicks" it now reports,
  for the last 24 hours, how many clicks were refused with a same-site Referer
  present and how many were charged. A high first number against a low second
  means the gesture check is costing real clicks and the signal is worth
  accepting; a low number means it is doing its job.

## 1.9.5 (superseded before release)
- Same-site Referer treated as proof of a human click. Replaced by 1.9.6,
  which measures it first.

## 1.9.5
- **A same-site Referer is now accepted as proof of a human click.** The
  pointer/key marker and the `armed` beacon are written by JavaScript, and
  in a few real-world cases neither rides along (extensions that rewrite
  links, in-app browsers, unusual event ordering) — the click was then
  dropped as `not_seen` or `no_gesture` even though a person clicked. A
  Referer from your own site is a second, independent signal: scripts that
  scrape the URL out of the page do not send one. Same-site Referer now
  satisfies both the viewability gate and the gesture gate.

## 1.9.3
- **Text domain changed to `reza-bitcoin-banner-ad-manager`** to match the WordPress.org slug
  (was `dwads`). `load_plugin_textdomain()` is now called on init. No
  translations exist yet, so nothing breaks.
- **SQL queries use `$wpdb->prefix` directly** instead of a `table()` helper
  method, satisfying Plugin Check's prepared-SQL checks.
- **Upload form config and the copy-address button** now use
  `wp_add_inline_script()` instead of raw inline `<script>` tags.
- Added `/* translators: */` comments where placeholders were ambiguous.
- Fixed a `prepare()` argument-count edge case in the banners admin list.

## 1.9.2
- The "Powered by Reza Bitcoin Banner Ad Manager from Reza Consulting" credit line is now opt-in
  (off by default) on new installs, matching the WordPress.org guideline that
  credits must default to not showing. Existing sites keep their saved choice.

## 1.9.1
- **"Maximum banners per upload" now saves what you enter.** A hardcoded
  `min( 20, ... )` in the save path had been silently rewriting any value above
  20 down to 20 since 1.2.1. The ceiling is now 200, purely as a sanity bound.
- **The real limit is PHP's, and the plugin now says so.** One request cannot
  carry more files than `max_file_uploads` (20 by default). The field description
  quotes that number, the drop box states which cap is actually in force, and a
  request that arrives exactly at the ceiling reports the truncation instead of
  letting banners vanish. Raising `max_file_uploads` in `php.ini` lifts it.

## 1.9.0
- **Drop several banners at once.** A drop box above the upload fields takes one
  file or many; each image gets its own set of fields, sorted so the same sizes
  sit together, with the detected size shown on each row. Near misses are
  labelled with the size the server will fit them to, and an image matching no
  allowed size is flagged before submitting.
- The existing **Maximum banners per upload** setting still caps the run: extra
  files are not added, and the message says how many were left and to upload
  them in another run. *Add another banner* still adds rows by hand.
- Implemented client-side only (`assets/upload.js`): dropped files are placed
  into the same per-row file inputs, so the POST shape, the cap and every
  server-side validation are unchanged. Browsers without `DataTransfer` never
  see the drop box.

## 1.8.8
- **“Advertise here” and “Fund this banner” can open in a new tab.**
  Settings → Link under the banner and Settings → “Fund this banner” link each
  gain an *Open the link in a new tab* checkbox, off by default. When on, the
  anchor gets `target="_blank"` (the rel stays `nofollow noopener`, so the new
  tab cannot reach back into the page).

## 1.8.7
- **Copy: no more "private" management-link framing anywhere user-facing.**
  The upload page introduction, the upload result page ("Save these
  management links...") and the README no longer call the link private. The
  remaining "private"/"privacy" uses in docs are about the wallet key (an
  xpub is still a privacy link) and about keeping the management pages out of
  public view — both accurate and intentional.

## 1.8.6
- **Every outgoing email is editable.** New Settings → Email copy section with
  the subject and body of all five emails: upload confirmation, approved,
  rejected, management-link re-sent and the admin upload notice. Bodies accept
  simple HTML. Placeholders fill in at send time: `{SITE_NAME}`, `{SITE_URL}`,
  `{LINK}` (that banner's management link), `{LINKS}` (one per uploaded banner),
  `{BANNER_ID}`, `{BANNERS}` (admin list) and `{ADMIN_URL}`. Existing installs
  inherit the new defaults, including the copy changes below.
- **Copy: the upload email no longer calls the link "private"** and no longer
  warns "Keep it somewhere safe … cannot be recovered without this email."
  Default body is now "Thanks for your upload. Here is the link for each
  banner." plus the links and the top-up instructions.

## 1.8.5
- **Per-banner daily cap is off by default.** (Amended: the runtime fallback in
  the click path also quoted the old 50 default; every reader of that option now
  defaults to 0. Existing installs that already saved 50 keep 50 — set it to 0
  once to switch the guard off, or delete the option to inherit 0.)
- **Per-banner daily cap is off by default.** It is now an opt-in guard
  (Settings → Human visitor checks → Maximum charged clicks per banner per day)
  for when a specific banner looks like it is being drained, rather than a
  budget imposed on every advertiser. When set, billing stops at the cap but the
  banner keeps serving — the site owner's choice to keep slots filled. The
  always-on per-visitor (3/day) and per-address (15/day, 10/hour) caps already
  bound the damage, so most sites never need the per-banner one.

## 1.8.4
- **Every cap now honours 0 = disabled.** The per-address hourly, per-address
  daily and per-visitor daily caps were clamped with max(1, ...), so setting 0
  silently became 1 and the cap could not be turned off — despite the help text
  saying it could. All caps now skip their check when set to 0.
- **The cap fields explain themselves.** The per-address-hour field had no
  description, the per-address-day field had none, and the section did not say
  that 0 disables or that caps stop billing rather than serving. Each cap now
  says what it protects and how to disable it, and the section intro explains
  that per-visitor/per-address caps stop a single person or script draining
  balances while the per-banner cap and click-rate brake protect each
  advertiser's money.

## 1.8.3
- **Legacy and testnet keys are refused at save time.** The plugin only accepts
  zpub (native segwit) and ypub (wrapped segwit) account keys now. An xpub is a
  legacy account key whose wallet sends change back into the same chain the
  banners are numbered from, so a change output could later become a banner
  address and be credited to the wrong advertiser. Descriptor wallets never do
  this, and a zpub/ypub is only ever produced by a descriptor wallet, so the
  prefix enforces the safe wallet shape. There are no legacy installs to
  support, so the risky key is simply refused with a clear message instead of
  accepted with a warning.
- The Address type dropdown no longer offers Legacy (1…); it follows the key
  (ypub → wrapped segwit, zpub → native segwit).
- Wallet help, the field description, the README key table and the Bitcoin Core
  note all updated: Core exports plain xpub even for segwit accounts, so the
  README now points Core users at importing the wallet into Sparrow and copying
  the zpub.
- Parsing still recognises xpub/tpub/upub/vpub so it can refuse them with an
  explanation rather than a generic "unsupported version" error.

## 1.8.2
- Documentation only. The Electrum instructions now say the master public key of
  a fresh native-segwit wallet is a **zpub** and that this is the key to paste
  (Address type: Native segwit). The earlier text just said "master public key"
  and left a user holding a zpub wondering whether it was the right thing.
- Clarified in the README and the settings help that the "type" line in Electrum
  (standard / 2FA / multisig) is not the descriptor-vs-legacy flag; since 4.6
  every new standard wallet is a descriptor wallet, and the key prefix (zpub /
  ypub / xpub) is what identifies the account type.
- xpub remains fully supported: legacy accounts and older wallets legitimately
  produce one, and existing banners keep their addresses.

## 1.8.1
- Documentation only, no behaviour change. The Settings screen gains a **Use
  this wallet for nothing else** section and the README a matching one, because
  the plugin credits a banner by reading the address's whole history and cannot
  tell a payment from a payment-shaped accident:
  - a dedicated wallet account, never used for anything else;
  - descriptor wallets (Electrum 4.6+, Sparrow, Bitcoin Core) keep change on
    `m/1/i`, which the plugin never derives, so change cannot land on a banner;
    standard/legacy wallets, which Electrum 4.5 could still create, put change
    on the next unused address of the *same* chain — the sequence banners are
    numbered from;
  - sweep the entire balance, never a partial amount, so no change output is
    created at all;
  - press "Check if the next address is unused" after changing wallet, restoring
    a backup, or wiping plugin data.
- The Electrum entry in the key table now says to check the wallet type, and the
  address-index field on Diagnostics points at the same section.

## 1.8.0
- **A click is never written off.** A click that reaches the charge statement is
  billed even when the balance cannot cover the price; the balance is allowed to
  go negative instead. Recording such a click as free meant the advertiser got
  the click and paid nothing, which is the wrong direction. The old
  `insufficient_balance` outcome is gone.
- **Underfunded banners stop being served.** Rotation now needs at least one
  click's worth of balance, so a banner holding dust can no longer fill a slot
  with impressions that can never be billed.
- **The banner list says why:** "Below one click (6 of 28 sats): not served".
- **A counter reset starts a new accounting window** (`reset_at`). The click-rate
  brake and the per-banner daily cap ignore clicks charged before the reset,
  which previously left a reset banner at "24 clicks to 1 impression" and tripped
  the 20% brake as soon as 20 fresh impressions arrived. The click log itself is
  untouched.
- Schema 1.5.0: `reset_at` on the banners table.

## 1.7.0
- **The swap provider field is now just the provider's embed code.** Paste the
  complete snippet — iframe, script tag, both — and it prints unchanged. The
  plugin no longer inspects the value, wraps a bare URL in a frame of its own,
  or adds a connector script.
- **The account link id, widget height and the extra tokens are gone.**
  `link_id` lives inside the pasted embed (the default carries the plugin's id),
  height comes from the embed's own `style`/`height`, and `{BANNER_ID}`,
  `{SITE_URL}`, `{SITE_NAME}`, `{HEIGHT}`, `{LINK_ID}` were all values anyone
  could type directly, so they only added a second way to say the same thing.
  `{ADDRESS}` stays: each banner has its own address, so it cannot be typed.
- A pasted embed without `{ADDRESS}` is still refused at save time, with the
  previous value kept.
- The top-up page now presents the two payment routes in the order people want
  them: convert something else with the widget first, then the address for a
  direct Bitcoin send. The old copy pointed at a widget that was rendered below
  it.

## 1.6.1
- **The exchange account link id is a field again.** 1.6.0 folded it into the
  snippet and left no obvious place to set it. It is now a small field under the
  embed, and it is what `{LINK_ID}` resolves to.
- Typing `none` in that field now removes the `link_id` parameter from the
  embed instead of leaving an empty one behind, and keeps the query string valid
  when `link_id` is the first parameter.

## 1.6.0
- **One field for the swap provider.** The old URL field, affiliate-id field and
  custom-HTML field are replaced by **Settings → Top-up page → Swap provider
  embed**, which takes a plain URL, an iframe, or a provider's complete embed
  block. It ships pre-filled with the ChangeNOW embed, so nothing needs setting
  up, and it is no longer tied to one provider.
- **More tokens:** `{ADDRESS}`, `{LINK_ID}`, `{BANNER_ID}`, `{SITE_URL}`,
  `{SITE_NAME}`, `{HEIGHT}`. An unrecognised token is dropped instead of being
  printed into a payment URL.
- A pasted script tag needs `unfiltered_html`; an iframe or a URL does not. A
  snippet without `{ADDRESS}` is rejected rather than saved, because the widget
  would have nowhere to send funds.
- **Wording:** copy that implied Bitcoin is now "your cryptocurrency or regular
  money of choice" — the upload introduction, the payment email, the wallet
  page, the frame title, the QR alt text and the price description. The direct
  send line still says Bitcoin on purpose: the address is a Bitcoin address and
  sending another coin to it would be lost.
- Existing installs keep working with no migration: an empty new field falls
  back to the previously saved URL or HTML, including a saved `link_id`.

## 1.5.1
- **Reset impressions**, per banner, from the admin banner list. Zeroes the
  impression counter and deletes that banner's stored impression rows, so the
  de-duplication window and the click-rate brake start from a clean slate.
  Clicks charged, the balance, the money already spent and the click log are all
  kept: a reset must never look like a refund or rewrite the billing record.
  Administrators only (`manage_options`), POST with a nonce, and confirmed before
  it runs. The click rate shows "—" until new impressions arrive.

## 1.5.0
- **Impressions are viewable impressions.** The ad script reports when at least
  half the creative has been on screen for a second, and only then does the
  counter move. Turn `impression_viewable` off for the old
  count-on-request behaviour.
- **A click must follow a visible banner.** A token that was never seen, or was
  clicked within `click_min_dwell_ms` (default 400) of becoming visible, is
  redirected but not charged.
- **Real browser metadata required.** `Sec-Fetch-*` presence is checked on the
  beacon and `Sec-Fetch-Mode: navigate` on the click; scrapers send neither.
- **Pointer or key press required** before a click is billable
  (`require_gesture`).
- **Invisible decoy link** in every slot (`honeypot_enabled`); anything that
  follows it is flagged and never billed again.
- **Caps that bound the loss:** charged clicks per visitor per day (3), per
  address per day (15), and per banner per day (50). The hourly per-address cap
  drops from 40 to 10.
- **Click-rate brake:** above `click_rate_ceiling_percent` (20) with at least
  `click_rate_min_impressions` views, the banner stops billing for the rest of
  the rolling day.
- **Fixed a counting bug from 1.4.0** where the de-duplication query matched the
  row the same request had just written, so an impression could never be
  counted at all. The check now only looks at rows this visitor actually saw,
  and never at the current one.
- Schema 1.4.0: the impressions table gains `seen_at` and `armed_at`, plus a
  `(banner_id,seen_at,created_at)` index.
- New endpoints `POST /wp-json/dwads/v1/seen` and `/armed`.
- The management page note now says impressions require the banner to have been
  on screen.

## 1.4.0
- Impression counting is no longer "requests answered". A serve now counts
  once per visitor per de-duplication window (setting
  `impression_dedupe_hours`, default 24, 0 restores the old behaviour), and
  requests with no user agent or a crawler user agent are ignored entirely. The
  counter an advertiser reads now tracks people rather than page loads.
- The management page summary is split into *Clicks charged* (billable),
  *Impressions* (times shown) and *Click rate* (clicks ÷ impressions), with a
  line underneath explaining the counting rules.
- The admin banner list labels the second figure "impressions" instead of
  "shown".
- Schema 1.3.0: the impressions table gains a hashed `visitor` column and a
  `(banner_id,visitor,created_at)` index for the de-duplication query.
- Mobile: the summary tiles are two columns under 560px, three above, and long
  balances wrap inside their tile instead of spilling into the next one.

## 1.3.2
- Fixed the management page washing out on phones in dark mode: the dark rules
  sat before the light ones in the stylesheet, so at equal specificity the light
  background won while the dark text colour still applied — pale text on a white
  card. The dark block now comes last, covers the summary tiles and notices, and
  declares `color-scheme` per branch.
- The upload form brings its own font stack. It used to inherit the theme's
  decorative face — Courier New on Dissent Watch — which ran through the body
  copy and the size list. It is now system sans, and left-aligned even when the
  theme centres its content column.

## 1.3.1
- Removed the "This page is read-only…" paragraph from the banner management
  page. The page is still read-only; it just no longer explains that on every
  visit.

## 1.3.0
- The credit line now appears only on the plugin's own pages — the upload form
  page, the banner management page and the invalid-link page — instead of the
  footer of every page on the site. Ordinary posts and pages never show it, even
  when they display banners.

## 1.2.9
- The footer credit also appears on the plugin's standalone pages — the banner
  management page and the invalid-link page — which build their own document
  and never run `wp_footer`.

## 1.2.8
- Optional second link under each creative: “Fund this banner”, opening that
  banner's own management page. Same style as “Advertise here”; on by default,
  text and alignment configurable, `none` disables it, and the widget and
  shortcode take per-placement overrides (`fund`, `fund_text`, `fund_align`).
- The two links never share a side: when their alignments collide the fund
  link moves to the opposite side. On creatives too narrow for both, they
  stack on separate lines rather than running past the image.
- The disclaimer at the bottom of the management page is now a setting
  (Uploads → Management page disclaimer) and defaults to empty; the fixed
  “balances are never refunded / keep this link private” sentence is gone.

## 1.2.7
- Optional credit line on every public page: “Powered by Reza Bitcoin Banner Ad Manager
  from Reza Consulting”, with the plugin name linked to the repository and the
  company name linked to reza.consulting. Settings → Display → *Show a small
  credit line in the footer*, on by default.

## 1.2.6
- Responsive slots: `[dwads slot="728x90" slot_mobile="320x100"]`, or
  `data-dwads-slot-mobile` on a raw div, names a second size for narrow
  screens. The loader asks for the size that fits the viewport and swaps it
  when the window crosses the breakpoint (600px by default, filterable with
  `dwads_mobile_breakpoint`).
- If the narrow size has no banner, the wide creative is served so the slot is
  not left empty; `fallback="off"` disables that.
- Widget gains a "Size on phones" option and the admin snippet builder emits
  both attributes.
- A creative that has to shrink to fit its column no longer leaves the slot
  reserving its natural height.

## 1.2.5
- Management links shown right after an upload open in a new tab, so the
  advertiser does not lose the upload screen when checking a banner.

## 1.2.4
- Fitted (auto-fit) banners are saved at 90% quality instead of the WordPress
  default 82, and get a light sharpen pass after the downscale, so resized
  JPEGs stay visibly crisper. Both are filterable: `dwads_editor_quality` and
  `dwads_autofit_sharpen` (0 disables the sharpen).

## 1.2.3
- Optional link underneath each banner: real text in the page flow, aligned to
  the image (left, centre or right), site-wide or overridden per widget and per
  shortcode. Empty slots still render nothing.
- The link falls back to the page containing `[dwads_upload]` when no address is
  set, and `none` switches it off without clearing the other fields.

## 1.2.2
- Warning under the extended public key field, in the wallet help and on the
  Diagnostics screen: deleting plugin data resets the address counter, so
  re-using the same key hands already-funded addresses to new banners.
- Diagnostics gains a starting address index and a check that reports whether
  the next address already has on-chain history.

## 1.2.1
- Near-miss uploads are fitted to the closest allowed size by aspect ratio,
  scaled and centre-cropped, with a hard limit of 8% crop. Original dimensions
  are stored and shown to both advertiser and admin.

## 1.2.0
- Size list carries labels, notes and a "recommended" marker, and drives the
  guidance shown on the upload page.
- Editable upload page introduction.

## 1.1.3
- Added 336x280 and 320x100 to the default sizes.

## 1.1.2
- Added the 250x250 square to the default sizes.

## 1.1.1
- Advertisement label anchored to the creative instead of the slot.

## 1.1.0
- Advertisement label, centring, read-only management page, keywords at upload,
  recoverable management links, advertiser emails and a click log.
- Real client address behind Cloudflare / reverse proxies (de-duplication fix).

## 1.0.3
- Settings are read from the database and verified after save, so a stale object
  cache or a refused write is reported instead of silently redisplaying.

## 1.0.0
- First working build: xpub derivation, pay-per-click balances, snippet loader,
  upload and management pages.
