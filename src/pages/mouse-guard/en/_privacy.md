Catsle is an iPhone and iPad game where you defend a cat house in the middle of the screen from mice coming from every side. It's run by an independent developer. This policy explains what the app keeps, where it keeps it, and what reaches us.

## At a glance

| | Catsle |
|---|---|
| Personal information we receive | Only your email address and message if you email us. The app doesn't send us your game records. While you play Duo, your connection address (IP) passes through our connection server, but it isn't stored (section 2). |
| Why | To reply to you · to connect you with a friend in Duo · to block too many connection attempts |
| How long we keep it | We delete email within one year after we've finished replying, or sooner if you ask. Your Duo connection address isn't stored. The Duo room record (which contains no connection address) is deleted after both players leave (usually within 10 minutes). |
| Sharing or selling | None. We don't sell or share personal information. In Duo, each device receives the other's connection address (IP), and the host's progress copy goes to the friend's device (section 2). |
| Service providers or transfers | Only when you use Duo: Cloudflare, Inc. (USA) runs the connection server and relay for us (section 2). Otherwise none. |
| Analytics, advertising or crash-reporting tools | None in the app |
| Your rights | Section 5 below |
| Contact | Catsle developer · contact@sehahub.info |

## 1. Your game stays on your device

- There's no sign-up or login. We don't collect your name, email or device identifiers.
- Your progress (Bells, Shop, Cats, Goals, Book) and settings (stick position, sound, vibration, language) are stored only in the app's storage on your device. During Duo, a reconnect token (room code and so on) is also stored briefly and deleted when the run ends.
- Playing on your own doesn't use the internet and doesn't send your records anywhere (even the fonts are inside the app). We can't see your records. The app uses the internet only when you start Duo; what goes to your friend's device then is described in section 2.
- If you back up your iPhone or iPad (including iCloud Backup), your records may be included in that backup. Apple manages backups under your account; we can't see them.

## 2. When you play Duo

Duo lets you join a friend with a 6-character code and play one run together. The following happens only in app versions that include Duo, and only when you start Duo yourself.

- **What goes to the connection server** — A connection server we run (catsle-duo.sehahub.info) connects the two devices. What it receives: your connection address (IP), the room code, the app version, and the connection details the two devices need to find each other (these contain connection addresses). The headers that always come with an internet connection (such as app type and language) and the connection time also reach it, but the server reads only the connection address. Your name, account and device identifiers are not sent.
- **What the connection server keeps** — Only the room record (room code, app version, a random token used to reconnect, and a temporary relay credential), kept while the run goes on and deleted after both players leave (usually within 10 minutes). The room record contains no connection address. Connection details are only handed on to your friend's device and not kept. To block too many connection attempts, your connection address is not kept as is; a transformed value (a hash) is counted only in the server's memory in 10-minute windows and never written to storage. Request logging on the server is turned off.
- **What goes to your friend's device** — The connection addresses (IP) in the connection details reach each other's devices, even if you end up connected through the relay. Once the run starts, what you do (stick, card choices and so on) and a copy of the host's progress (Bells, Shop, Cats and so on, used to compute the run together) go between the two devices, not through our connection server. The friend's device doesn't store the host's copy. Share your code only with friends you trust.
- **What goes to Cloudflare** — When the two devices look for each other, your connection address goes to Cloudflare's address-lookup server (STUN). When a direct connection isn't possible (for example on a mobile network), the game goes through Cloudflare's relay server. What you send is encrypted, so the relay can't read it. The temporary relay credential stops working after 4 hours.

The connection server and relay run on facilities operated by Cloudflare. This means we entrust processing to Cloudflare and your information may be transferred outside Korea, as set out below. Under Korea's Personal Information Protection Act, this transfer is based on Article 28-8(1)(3) (entrusting processing or storage needed to provide the service you use).

| | |
|---|---|
| Recipient | Cloudflare, Inc. (USA) |
| Contact | privacyquestions@cloudflare.com |
| Countries | The United States and other countries where Cloudflare operates data centers |
| What is transferred | Connection address (IP), connection headers (app type, language) and connection time, room code, app version, connection details, reconnect token, temporary relay credential · when the relay is used, the encrypted contents of the run |
| When and how | Over the network while you use Duo, encrypted |
| What Cloudflare does for us | Runs the connection server (connecting two devices, blocking too many attempts), address lookup (STUN) and the relay |
| How long it's kept | Connection addresses aren't stored. The room record is deleted after both players leave (usually within 10 minutes; Cloudflare's recovery copy may keep it for up to 30 days). The temporary relay credential stops working after 4 hours. Records Cloudflare handles to operate its own services follow Cloudflare's privacy policy. |

If you don't want this transfer, don't use Duo. You can keep playing on your own as before.

## 3. Permissions

- The app doesn't ask for camera, microphone, location, contacts, photos or notification access.
- Your device vibrates briefly when a mouse hits the cat house. This just uses your device's haptics and collects nothing.

## 4. What Apple handles

- App Store purchases, payments and refunds are handled by Apple under Apple's privacy policy. We don't receive payment information and don't know who bought the app.
- If you've turned on "Share With App Developers" (Settings › Privacy & Security › Analytics & Improvements), we may see some crash reports and usage statistics that Apple collected, in a form that doesn't identify you. This isn't collected by any tool inside the app, and you can turn it off with that switch.

## 5. Deleting and your rights

- Deleting the app removes all progress and settings from your device. We have no copy.
- What remains after deleting the app — records included in a device backup.
- The only personal information we hold is email you send us (your Duo connection address isn't stored and the room record is deleted after both players leave, so there's nothing else to delete). Email us to see, correct, delete or stop the use of it, and we'll handle it without delay. A legal guardian can ask the same way.

## 6. Contact

- Catsle developer
- contact@sehahub.info
- We use your email address and message (including attachments) only to reply. We don't use them for anything else or give them to anyone.
- We delete it within one year after we've finished replying, or sooner if you ask.

## 7. When this policy changes

- We post what's changing, why, and the effective date on this page before it takes effect, and keep earlier versions available.
- Any change that starts sending records or other information off your device (a server, analytics tools and so on) will be announced 30 days before it takes effect, and noted in that app version's release notes.
- Changes that collect less, or describe what we already do more accurately, may take effect on the day we post them.

---

Effective: January 10, 2027 (until then, the [December 7, 2026 version](/mouse-guard/en/privacy-2026-12-07/) applies)

What changed (effective January 10, 2027 · posted December 9, 2026) — We're preparing "Duo", where you join a friend with a code and play together, so section 2 now explains what passes through the network in Duo and what Cloudflare does for us. It applies only when you start Duo in an app version that includes it; playing on your own doesn't change. Because this change starts sending information off your device, we're announcing it 30 days before it takes effect (section 7). Adding section 2 moved the later sections down by one.

Previous versions: [December 7, 2026](/mouse-guard/en/privacy-2026-12-07/) · [December 2, 2026 (first version)](/mouse-guard/en/privacy-2026-12-02/)
