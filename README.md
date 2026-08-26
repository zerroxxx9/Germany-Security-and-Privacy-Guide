# Privacy / OPSEC Checklist

## Accounts & Authentication
- [ ] Use a password manager
- [ ] Never reuse passwords
- [ ] Always use MFA
- [ ] Never give real answers to security questions, generate random ones
- [ ] Delete old/unused accounts
- [ ] Check HaveIBeenPwned and HaveIBeenSquatted regularly
- [ ] Check privacy settings of all social media accounts
- [ ] Use a FIDO2 hardware security key (e.g. YubiKey) for SSH keys and PAM U2F on sudo/login

## Email & Messaging
- [ ] Always use email aliases (Proton / Tuta)
- [ ] Use private messengers (Signal, SimpleX, Briar)
- [ ] Consider mailbox.org / Posteo as German/EU-hosted alternatives to Proton (Swiss), both support pseudonymous signup, even cash-by-mail payment

## Browser & Search
- [ ] Switch to Firefox-based hardened browser (LibreWolf) or Mullvad Browser/Brave
- [ ] Switch search engine (DuckDuckGo / SearXNG)
- [ ] Install uBlock Origin
- [ ] Disable third-party cookies
- [ ] Enable canvas/fingerprint resistance (resistFingerprinting) and check WebGL fingerprinting
- [ ] Use multi-account containers to separate personas (shopping, work, throwaway, etc.)
- [ ] Enforce total cookie protection/partitioning (cookieBehavior=5) with session-only cookie lifetime
- [ ] Enable resistFingerprinting + first-party isolate + Global Privacy Control
- [ ] Force HTTPS-only mode
- [ ] Disable WebGL, WebAudio, battery API, clipboard events, push, and notifications
- [ ] Default-deny camera/mic/geolocation/notification permissions
- [ ] Disable DNS prefetch, speculative connections, and network predictor/prefetch
- [ ] Trim referrers on cross-origin requests
- [ ] Disable Safe Browsing remote download checks (no hash uploads to Google)
- [ ] Disable built-in password manager/autofill/formless capture, use an external manager (e.g. KeePassXC) instead
- [ ] Disable telemetry, Shield studies, Pocket, and urlbar search suggestions/history/quicksuggest
- [ ] Cap hardware concurrency reporting (dom.maxHardwareConcurrency) to reduce CPU-core fingerprint surface
- [ ] Use strict content-blocking / tracking protection (cryptomining, fingerprinting, email, social trackers)
- [ ] Keep letterboxing enabled by default, disable only where usability requires it
- [ ] Disable history in disposable/wiped profiles
- [ ] Run separate browser profiles by trust level: persistent real-identity, Tor-routed disposable (sanitize-on-shutdown), Tor-routed persistent pseudonym
- [ ] Keep only minimal trusted extensions in hardened profiles (ad/tracker blocking, containers), avoid unrelated utility/dev extensions

## Network & DNS
- [ ] Use a VPN (Proton / Mullvad)
- [ ] Pick ONE DNS layer, don't stack (e.g. Cloudflare + NextDNS + VPN DNS simultaneously)
  - Default to VPN's own DNS if using a VPN
  - NextDNS if you want tracker-blocking without a VPN
- [ ] Enable ECH (Encrypted Client Hello)
- [ ] MAC randomization on home network
- [ ] Run OpenWRT
- [ ] Separate network/VLAN for IoT devices
- [ ] Disable UPnP on router
- [ ] Self-host DNS-over-HTTPS
- [ ] Run WireGuard/VPN with your own exit node
- [ ] Set up Rayhunter on TP-Link M7350 (IMSI-catcher detection)
- [ ] Run a local Tor SOCKS5 client for routing specific browser profiles (not a system-wide transparent proxy)

## Devices & Physical Security
- [ ] Full disk encryption
- [ ] RFID-blocking wallet
- [ ] Faraday bag for phone/laptop
- [ ] Google Pixel with GrapheneOS
- [ ] Prefer PIN/password over Face ID/Touch ID where legal compulsion to unlock is a concern (border crossings, police)
- [ ] Set up SIM-swap protection / request a port-out PIN from your carrier
- [ ] Strip EXIF/metadata from photos and documents before sharing
- [ ] Maintain encrypted 3-2-1 backups (FDE alone doesn't help without backups)
- [ ] Shred receipts, shipping labels, documents, etc.
- [ ] Avoid unnecessary IoT devices (or isolate on separate network, see above)
- [ ] Install offline, wired security cameras (wireless ones can be jammed)
- [ ] Lock screen immediately on idle (zero lock-delay), hide notification content on lock screen
- [ ] Install OpenSnitch (outbound connection firewall/monitor)
- [ ] Use BleachBit for secure file/cache cleanup
- [ ] Set sysctl kernel hardening values
- [ ] Enable a firewall

## Payments & Financial
- [ ] Use virtual credit cards
- [ ] Prefer cash for everyday purchases (Germany is unusually cash-friendly)
- [ ] Monero for private transactions
- [ ] Request annual free Schufa-Selbstauskunft, ask specifically for the "Datenkopie" (Art. 15 DSGVO), not the "kostenlose Bonitätsauskunft"

## Data Broker & Registry Removal
- [ ] Dox yourself first, search your own name/address/phone to see what's actually exposed before deciding what to remove
- [ ] Use databroker_remover (github.com/visible-cx/databroker_remover)
- [ ] Incogni for EU data broker removal
- [ ] Consider Hetzner / IONOS for self-hosting instead of Google Drive/iCloud (German-based)

## German-Specific Legal Rights & Registrations
- [ ] Melderegister-Auskunftssperre, request einfache or qualifizierte Sperre at your Einwohnermeldeamt to block address lookups (free, legal)
- [ ] Halterauskunftssperre (Kraftfahrt-Bundesamt), blocks license-plate-to-owner lookups
- [ ] §44 BMG Werbewiderspruch, objects to your Meldeamt passing your address to advertisers (do alongside, not instead of, the Auskunftssperre)
- [ ] DSGVO Art. 15 (Auskunftsrecht), right to request full disclosure of data held on you
- [ ] DSGVO Art. 17 (Recht auf Löschung), right to demand deletion
- [ ] DSGVO Art. 21 (Widerspruchsrecht), right to object to processing for direct marketing (stronger than a US-style opt-out)
- [ ] Unlist from phone books (Das Örtliche / Gelbe Seiten / Telefonbuch.de)
- [ ] Robinsonliste (Deutscher Dialogmarketing Verband), opt out of direct marketing
- [ ] Report unwanted marketing calls to Bundesnetzagentur (Rufnummernmissbrauch)
- [ ] Use Verbraucherzentrale Musterbriefe (templates) when filing Art. 15/17/21 requests
- [ ] Escalation path if a company ignores a request: file with BfDI or your Landesdatenschutzbeauftragte
- [ ] noyb.eu, files GDPR complaints on your behalf, publishes templates
- [ ] Check BSI's consumer-facing guides for official recommendations
- [ ] Remember: no legal obligation to give accurate data for pure marketing/loyalty signups, GDPR data minimization backs this up
- [ ] Note: since Dec 2021, prepaid SIM registration requires ID verification (§111 TKG), anonymous domestic burner SIMs no longer work; VoIP/eSIM virtual numbers from non-German providers still do

## Fake Identity / Alias Persona
- [ ] Fake name (random name generator)
- [ ] Fake birthday, keep consistent per persona, not randomized per site (matters for loyalty/rewards accounts)
- [ ] Fake address, only use non-residential/PO box if delivery isn't required; don't fabricate nonexistent addresses if mail is actually expected
- [ ] Dedicated alias email (Proton / Tuta)
- [ ] Dedicated virtual credit card
- [ ] Virtual phone number for SMS verification (VoIP/eSIM from non-German provider, since domestic prepaid SIMs require ID per §111 TKG)
- [ ] Keep one consistent throwaway persona per context rather than regenerating per site
- [ ] silent.link / Monerica for anonymous eSIMs

## Data Poisoning
- [ ] Use browser extensions that generate fake clicks/searches (AdNauseam, TrackMeNot), combine with other structurally different tools so a single tool's "signature" isn't itself identifiable
- [ ] Rotate fake demographic info (age, gender, location) on platforms that don't require accuracy
- [ ] Periodically search random/unrelated terms to break query-history profiling (mainly relevant if forced to use Google/Bing)
- [ ] Fill optional profile fields (interests, income, occupation) with randomized data on unverified services
- [ ] Sign up for giveaways/newsletters with plausible-but-false demographic data to pollute broker databases at the source
- [ ] Abandon shopping carts for products outside your real interests to dilute retargeting categories
- [ ] Give AI-generated/random free-text answers in optional survey/funnel questions instead of skipping (blank fields get inferred behaviorally; false answers don't)
- [ ] Occasionally engage with content categories outside your real interests on recommendation-algorithm platforms
- [ ] Slightly vary fingerprint-relevant settings between sessions where plausible (language, timezone within realistic travel patterns)
- [ ] Vary your browser's "homepage"/first clicks after opening, start-of-session behavior is a strong identity signal
- [ ] For voice assistants (if used at all), occasionally ask unrelated, harmless questions to dilute the ad-targeting interest profile
- [ ] In forums/comments under pseudonyms, occasionally mention inconsistent location/timezone cues (weather, store hours) to hinder stylometric geolocation
- [ ] Use round-up/savings apps with synthetic purchases sparingly as noise, only if that data is shared with third parties anyway
- [ ] Use in moderation, some tools can trip fraud detection/CAPTCHAs
- [ ] Avoid poisoning anything with legal/contractual weight (same rule as fake identity section)
- [ ] Be aware of the ceiling effect, beyond a certain noise level ML models flag "poisoning behavior" itself as a signal; aim for credible noise, not maximum noise

## Misc / To Investigate
- [ ] Kodi TV

## Resources
- kuketz-blog.de
- madaidans-insecurities.github.io
- justdeleteme.xyz/en
- justgetmydata.com
- justwhatsthedata.github.io
- tosdr.org/en
- rejectconvenience.com/privacy-visualizer
- allthingssecured.com (alias/pseudonym creation guide)
- eff.org/issues/privacy

## Thanks
- shadow-absorber
- bit.d