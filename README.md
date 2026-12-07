<div align="center">

# RADAR: SCAN & CHAT

### Stop scrolling. Start a signal.

**One scan. One conversation. A whole new way to connect.**

Hold to scan. Start with words. Earn the next step together. Then play a round, make a call, or build a Hood with your people. Radar is social discovery with a point: meeting someone—not feeding another endless feed.

<sub>Tested by the developer and working across multiple Android phones.</sub>

[![GET RADAR — ANDROID APK](https://img.shields.io/badge/GET_RADAR-ANDROID_APK-00D5D8?style=for-the-badge&logo=android&logoColor=white)](https://github.com/masterfrequency/radar-scan-chat/releases/latest/download/Radar-Scan-and-Chat.apk)
[![SEE ALL RELEASES](https://img.shields.io/badge/SEE_ALL-RELEASES-20202B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/masterfrequency/radar-scan-chat/releases)

<img src="assets/radar-hero.png" alt="Promotional artwork for Radar: Scan & Chat, with a neon city and a stylized phone" width="900">

<sub>Promotional artwork—not an in-app screenshot.</sub>

**No public feed. No follower race. No instant camera roulette. Just a signal—and what you choose to make of it.**

</div>

---

## A conversation that actually goes somewhere

Most social apps are built to keep you looking at a screen. Radar is built to get two people talking.

Start with text. Get to know each other. As the connection grows, new ways to interact open up **together**. Every step gives you something new to do—and leaves the choice with both people.

### Scan in. Say hello.

Hold the Scan control to transmit and look for a live match. Prefer a direct start? Connect with a Radar add code, then compare identity fingerprints before confirming the contact.

### Earn the next step together.

Radar’s progression ladder has five rungs:

**Skip → Trace → Carrier → Duplex → Clear**

Start with text and reactions. Build toward voice notes, images, live voice, and a lasting contact. The camera is never switched on just because you reached a level: it takes another clear, mutual yes inside the call.

The rule is simple: **unlocking means you can ask—not that the other person has to accept.**

### Give the chat a spark.

When the conversation needs a nudge, open a game. Radar’s text-game lineup includes:

**Hangman · Alphabet Sprint · Orb Payback · Flick or Flirt · This or That · Emoji Charades · Trust Teller · Number Logic · Trivia Blitz**

Want to do more than type? Jump into voice-turn games, picture-reveal rounds, and camera hunts—there is always another way to break the ice. Game invitations let both players choose whether to join. Sparks power the game and reward loop.

### Find your people.

A **Hood** is Radar’s shared community space. Create one or join one. Meet the owner, request to join, or accept an invitation. Hoods bring together member roles, speaker selection, chat and media surfaces, themes, moderation controls, and shared activity. Earn **Hood Love** together and shape the space around your crew.

## More than a username

Build a profile people can recognize. Collect Sparks through the app’s conversation and game loops. Explore Radar in **nine interface languages**: English, Croatian, Simplified Chinese, Russian, Japanese, Hindi, Brazilian Portuguese, Spanish, and German.

Radar’s interface also includes WebRTC-based calling and Android notifications. Network conditions and device permissions still matter—but when you are ready to hear a real voice, the call flow is there.

## Your connection. Your call.

Consent is part of the product, not an afterthought. Media offers need the other person’s acceptance. You can block someone, check suspicious links, and prepare a signed safety report. Recent chat messages are left out of a report unless you turn that option on. If the direct report attempt fails, Android’s share sheet gives you another route to keep or send the evidence.

## Ready to find your signal?

1. Download **[Radar-Scan-and-Chat.apk](https://github.com/masterfrequency/radar-scan-chat/releases/latest/download/Radar-Scan-and-Chat.apk)** from the latest GitHub Release.
2. Open the APK on your Android device and follow the installation prompts. Android may ask you to allow your browser or file manager to install apps from that source.
3. For a file check, compare its SHA-256 with the release value below.

| Android release | Download size | SHA-256 |
|---|---:|---|
| `Radar-Scan-and-Chat.apk` | 193,091,393 bytes (about 184 MiB) | `96a01a0b0b4ece73963c9e512b36fc605b9d0520a86721442c677c526fc99033` |

The checksum tells you whether the downloaded file matches this release asset. It is not a security certification.

---

<details>
<summary><strong>Technical details & straight talk</strong></summary>

### Progression, under the hood

The reviewed Android source ties progression to reciprocal turns, distinct sessions, elapsed time, and mutual assent at later rungs—not just a pile of messages. Its current ladder configuration lists these minimums:

- **Trace:** 12 reciprocal turns, one session, and at least 8 minutes.
- **Carrier:** 40 reciprocal turns across two sessions and at least 12 hours, plus mutual assent.
- **Duplex:** 90 reciprocal turns across three sessions and at least 48 hours, plus mutual assent.
- **Clear:** 140 reciprocal turns across four sessions and at least 96 hours, plus mutual assent.

Both clients compare local rung, program, and trace data before ratifying a step. That is an in-app progression mechanism—not an independent certification or externally anchored proof that a modified device cannot tamper with its state. Thresholds describe the reviewed source snapshot and may differ from another build.

### Identity, privacy, and service data

The Android client contains signed identity cards, fingerprint checks, ephemeral P-256 ECDH session setup, and AES-GCM message-encryption components. Hood key-wrap and message code uses RSA-OAEP and AES-GCM. The relay routes client payloads and stores Hood ciphertext without a message-decryption path in the reviewed server code. These components do **not** prove every message, media item, call, or report is end-to-end encrypted; the relay cannot verify that every client sealed every payload before sending it.

Radar is not serverless or anonymous. The relay stores identity cards and add codes, confirmed-contact relationships, block records, profile hashes, activity timestamps, and Hood membership, roles, invitations, join requests, bans, messages, and related activity. It can process stable fingerprints, routing tags, timing, and relationship metadata even when message content is ciphertext.

The relay uses different delivery paths:

- **Live tag-routed payloads** can wait in process memory for up to 90 seconds and are lost on relay restart. The relay sees each routing tag and payload. It consumes a subscription after delivery, but does not prove that clients choose fresh or unlinkable tags.
- **Offline messages for confirmed contacts** use a SQLite outbox with sender and recipient fingerprints, an opaque envelope, and a timestamp. It is capped at 50 items per recipient and has a nominal 20-minute age limit; a pull, block, or periodic cleanup removes entries. Unconfirmed contact requests are not queued this way.
- **Hood messages** are stored as ciphertext with sender, Hood, epoch, nonce, sequence, and time metadata so the service can route and return them. Hood data is subject to Hood deletion and inactivity cleanup.

The supplied relay store uses SQLite with write-ahead logging; the reviewed server code does not establish database-at-rest encryption. Public WebSocket security, proxy access logs, filesystem protection, backups, and host security depend on deployment. The relay binds to loopback and expects a correctly configured TLS reverse proxy.

The Android app uses SQLCipher for its local Room database. That protects the database file; it does not prove every stored message body is separately app-encrypted. The reviewed account-erasure path does not visibly remove every Hood v2 record associated with an identity, and operator backups may outlive removal from the live database.

### Safety, calls, and feature boundaries

The client’s link scanner is heuristic, not a guarantee against malicious links. The reviewed media-classifier component is an always-clear stub, not automatic media screening. Screenshot protection is deterrence, not prevention. Blocking is enforced for several contact and offer operations, but not shown to cover every anonymous-scan or Hood path.

The Android client creates a device-signed report package and attempts to send it to a separate HTTPS report service; the share sheet is the fallback. That service is not the message relay, and its server implementation was not included in the supplied relay archive, so delivery and human-review outcomes were not verified. Calls use WebRTC UI with STUN configuration; a complete call-security, TURN, or all-network review was not performed.

The relay includes a Hood history/catch-up operation, but its frame validation appears inconsistent with the required protocol field. Reconnect catch-up should be verified before it is relied on. No fixed Hood capacity is stated because the reviewed client and relay paths disagree.

### Android, relay, and review scope

The supplied Android source declares **Android 8.0 / API 26 minimum**, targets and compiles against **SDK 36**, and configures **arm64-v8a** and **x86_64**. The supplied relay uses TypeScript, WebSockets, SQLite, and Node.js **22.5 or later**. Its local test command is `npm test`; separate live-smoke scripts are also present.

The developer confirms that the app has been tested and is working across multiple Android phones. The published APK also includes the source-referenced game media: 200 Guess Image WebP images and 360 Echo Tongue audio files. This README update did not repeat hands-on device tests or build/install the APK. The supplied source archives contain conflicting version and handoff documents; relay automated tests and live-smoke scripts were not run for this update, and no production-deployment review or independent security audit was performed.

**This public repository stays source-free.** It contains the README and promotional artwork; the APK is attached to the GitHub Release.

</details>

---

**Find the signal. Build the connection.**
