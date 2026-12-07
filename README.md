<div align="center">

# RADAR: SCAN & CHAT

### Find your signal. Turn a scan into a real connection.

**Discover. Verify. Talk. Play. Build together.** Radar is an Android social app built around direct conversations—not an endless public feed. Start with a live scan or a contact code, get to know someone through text, and unlock more ways to connect as the conversation develops.

[![Download Radar for Android](https://img.shields.io/badge/DOWNLOAD-Android_APK-00C9D5?style=for-the-badge&logo=android&logoColor=white)](https://github.com/masterfrequency/radar-scan-chat/releases/latest/download/Radar-Scan-and-Chat.apk)
[![See all releases](https://img.shields.io/badge/VIEW-All_Releases-20202B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/masterfrequency/radar-scan-chat/releases)

<img src="assets/radar-hero.png" alt="Promotional artwork for Radar: Scan & Chat, with a neon city and a stylized phone" width="900">

<sub>Promotional artwork—not a screenshot of the installed app.</sub>

</div>

---

## A different kind of social app

Radar is for people who would rather start a conversation than perform for a feed. Discovery leads into a direct connection, conversations can develop at their own pace, and shared games give two people something to do beyond asking “so, what do you want to talk about?”

There is no public popularity feed to keep up with. The focus is on the people you choose to connect with and the conversations you choose to continue.

## Scan, connect, and know who you added

Radar’s Scan flow uses a **hold-to-transmit gesture** to start a discovery session. The reviewed client implements a six-second transmission hold. Scan is a discovery feature, not a promise of exact distance, live location, or a guaranteed number of people nearby; the reach-style interface should not be read as a verified proximity meter or user count.

You can also connect through a Radar add code. Contact cards use signed identity data and let you review a fingerprint as part of deciding whether the identity is the one you intended to add. Add codes include a checksum to help catch mistakes. A code or fingerprint can help check identity consistency, but it does **not** prove someone’s real-world identity or guarantee that a contact is trustworthy.

Contact requests depend on a live connection in the reviewed flow. Do not assume that a request made while offline will be queued and delivered later. The separate offline message outbox is for already-confirmed contacts.

## Let a conversation open new ways to connect

Radar’s progression path is named **Skip → Trace → Carrier → Duplex → Clear**. The reviewed client ties progression to reciprocal participation rather than simply sending a large number of messages. Both clients compare local progression, program, and trace data before ratifying a step.

Progression is not a badge from an independent authority, and it is not externally anchored proof that a device or user cannot tamper with its state. Treat it as an in-app conversation pathway—not a security certification.

As more interaction modes become available, **an unlock is not consent**. A person can offer selected media, but the other participant still needs to accept that offer before it is received. You remain in control of whether to continue a conversation or accept a new kind of interaction.

## Chat first. Games when you want them.

Text is the starting point. When you both want a change of pace, Radar includes a growing collection of conversation games. The reviewed source registers nine text games:

- **Hangman** and **Alphabet Sprint**
- **Orb Payback** and **Flick or Flirt**
- **This or That** and **Emoji Charades**
- **Trust Teller**, **Number Logic**, and **Trivia Blitz**

The source also includes voice-turn, image-reveal, and camera-based game formats, including **Hold the Note**, **Echo Tongue**, **Guess the Image**, **Zoom In**, **Ghost Hunt**, and **Color Hunt**. Some of these formats rely on bundled audio or image assets. The supplied Android source snapshot did not contain every referenced media file, so availability of every round in the downloadable APK has not been independently confirmed here.

Games use **Sparks** for entry and rewards. A match starts with an invitation, so both players get a choice about playing. Sparks are an in-app reward balance; they are separate from Radar’s conversation-progression ladder.

## Make a profile. Earn Sparks. Shape your space.

Radar brings profiles, progression, and rewards into the same social loop. Profiles help people present themselves to their contacts. Sparks are tracked in a local Room database ledger in the reviewed Android client. **Hood Love** is a separate Hood-related value represented from relay snapshots; it is not the same thing as a personal Sparks balance.

Values shown in the app may depend on the installed build and service state. This page does not promise a fixed reward rate, exchange value, or permanent availability of any in-app balance.

## Hoods: a shared place for your people

A **Hood** is Radar’s community space. The reviewed client includes Hood creation and entry flows, owner controls, join requests, a roster and speaker selection, moderation controls, themes, chat and media interfaces, and community activity and reward surfaces. Code-join requests require owner approval, and invites are accepted by the invited person. The relay can send an owner alert while the owner is connected; that is not a guarantee of Android push notification delivery.

Hood messaging uses a client-side key design: the reviewed code wraps Hood epoch keys with RSA-OAEP and uses AES-GCM for Hood messages. The relay implementation stores Hood message ciphertext and key-wrap blobs without a message decryption path, alongside sender, Hood, epoch, sequence, and timing metadata. The client is responsible for generating and using the cryptographic keys; the server code alone cannot prove every client encrypts correctly or establish forward secrecy or complete revocation of keys already received.

The source includes a Hood history/catch-up operation, but a mismatch in its relay frame validation needs verification before reconnect history can be promised. Hood capacity and creation requirements can vary by release, so check the current app rather than relying on a fixed number here.

## Privacy, encryption, and what the service handles

The reviewed Android client contains signed identity data, fingerprint checks, ephemeral P-256 ECDH session setup, and AES-GCM message-encryption components. The relay source now supplied for review routes client payloads and stores selected opaque payloads without decrypting them. This is not proof that every message, media item, call, or report is encrypted end to end: the relay accepts payload bytes without independently proving that clients sealed them before sending.

The relay is **not serverless or anonymous**. Its SQLite store includes identity cards and add codes, confirmed-contact relationships, blocks, profile hashes, activity timestamps, Hood membership and roles, invitations, join requests, bans, and other Hood activity. The relay can therefore process stable fingerprints, relationship and community metadata, routing tags, timing, and delivery state even where the message body is ciphertext.

Radar uses different delivery paths with different retention behavior:

- **Live tag-routed delivery:** unmatched live payloads can wait in relay process memory for up to 90 seconds and are lost if the process restarts. The relay sees the routing tag and payload bytes. It consumes a subscription after delivery but does not prove clients choose fresh, unlinkable tags. Direct offers are also temporary in-memory records.
- **Offline messages to confirmed contacts:** a separate outbox stores sender and recipient fingerprints, the opaque envelope, and a timestamp in SQLite. It is capped at 50 queued items per recipient and has a nominal 20-minute age limit. A successful pull or block removes entries; periodic cleanup applies the expiry limit. This is not a queue for unconfirmed contact requests.
- **Hood messages:** the relay stores ciphertext plus sender, Hood, epoch, nonce, sequence, and timestamp metadata in SQLite so the service can route and return Hood messages. Hood records and related metadata remain subject to Hood deletion and inactivity cleanup.

The supplied relay store uses SQLite with write-ahead logging. The reviewed server code does not establish database-at-rest encryption. Proxy/TLS configuration, access logging, filesystem protection, backups, and host security depend on deployment and were not verified. The relay source binds to loopback and expects a correctly configured TLS reverse proxy for public WebSocket connections.

The Android client also uses SQLCipher for its local Room database. That protects the database file; it does not prove that every caller-supplied message body is separately stored as app-level ciphertext. An account-erasure operation exists, but the supplied store code does not visibly remove every Hood v2 record associated with an identity. Backup copies, if enabled by the operator, may outlive removal from the live database.

**In plain language:** Radar includes client-side cryptographic components, and the reviewed relay does not have a decryption path for stored Hood ciphertext. This review does not support a blanket promise of end-to-end encryption across every path, complete relay blindness, forward secrecy, anonymity, immediate complete erasure, a formal security audit, or protection from every attack. Do not treat Radar as a secure channel for highly sensitive information based on this page alone.

## Safety tools and user choice

The client includes **block** controls, consent for selected media offers, and a heuristic scanner for suspicious links. Link checks are a warning or filtering aid, not a guarantee that every unsafe link will be identified. Blocking is enforced for several contact and offer operations, but the reviewed source does not show it gating every possible path, including all anonymous-scan or Hood activity.

The Android client can create a device-signed report package. Recent messages are excluded by default and included only when the reporter explicitly turns that option on. The client attempts to send reports to a separate HTTPS report service and opens Android’s share sheet as a fallback. That service is separate from the message relay, and its server implementation was not part of the supplied relay archive; delivery and human-review outcomes have not been independently verified here.

The media-classifier component in the reviewed Android source is an always-clear stub, not an operating automatic media-screening system. Android screenshot protection is also only a deterrent; it cannot prevent every form of capture or copying. Use the controls available in the app and be thoughtful about what you share.

## Languages, calls, and notifications

The reviewed app includes interface locales for **English, Croatian, Simplified Chinese, Russian, Japanese, Hindi, Brazilian Portuguese, Spanish, and German**. This describes interface localization; it is not a claim that every message or game is automatically translated.

The client also contains WebRTC-based call UI and Android notification handling. Call setup and quality can depend on network conditions, device permissions, and service configuration. The static review did not establish that every call path works across every network or device.

## Android and relay technical snapshot

The supplied Android source declares **Android 8.0 (API 26) as its minimum SDK**, targets/compiles against **SDK 36**, and configures **arm64-v8a** and **x86_64** ABIs. These are source configuration details, not a substitute for checking compatibility on your own device. Version labels in the supplied source documentation conflict, so this page intentionally does not assign a source version name to the release APK.

The supplied relay uses TypeScript, Node.js **22.5 or later**, WebSockets, and SQLite. It validates protocol-v2 frame shapes and sizes and applies connection, frame, and operation limits. These checks are protective controls, not guarantees against abuse or service interruption. Its local test command is `npm test`; the package also contains separate live-smoke scripts. **Neither the tests nor the live scripts were run for this README update.** A test command being present is not a claim that it passed.

The public repository is intentionally source-free. It contains this product page and promotional artwork; the Android APK is distributed as a GitHub Release asset. The supplied Android and relay source archives and private review materials are not included.

## Download and install

1. Download **[Radar-Scan-and-Chat.apk](https://github.com/masterfrequency/radar-scan-chat/releases/latest/download/Radar-Scan-and-Chat.apk)** from the latest GitHub Release.
2. Open the downloaded APK on your Android device.
3. If Android asks, allow your browser or file manager to install apps from that source, then follow the on-screen prompts.
4. For the safest download, compare the APK’s SHA-256 value below with the file you received.

| Release file | Size | SHA-256 |
|---|---:|---|
| `Radar-Scan-and-Chat.apk` | 193,091,393 bytes (about 184 MiB) | `96a01a0b0b4ece73963c9e512b36fc605b9d0520a86721442c677c526fc99033` |

The digest identifies the release file; it does not by itself establish who built it or certify the app’s security.

## About this product page

Feature descriptions above are based on **static review of the supplied Android and relay source archives**. The archives contained conflicting version and handoff documentation. The current APK was not built, installed, or run as part of this review, and no tests, live smoke checks, full two-device validation, production-deployment review, or independent security audit were performed for this update. Where runtime availability or service behavior could not be established from the supplied code, the wording is deliberately qualified.

This public repository is for the product page, promotional artwork, and APK release—not for distributing the app’s source code.

---

**Scan for a signal. Stay for the conversation.**
