Privacy Policy for Capital Control: No Dice

Last updated: December 13, 2026

Capital Control: No Dice (“we”, “our”, or “us”) is a strategy board game developed by Anupam Saxena. This Privacy Policy explains how the app handles information when you use it.

---

Information We Collect

Capital Control: No Dice does not require you to create an account or provide your real name.

The app may store the following information locally on your device:

- Player display names and selected avatars or pawns.
- Saved player groups and player preferences.
- Local match data, including turns, movement cards, board positions, properties, money, game progress, and results.
- App settings and preferences.
- Online room-session information used to reconnect you to a room, as described below.

Local match data, saved player groups, and preferences are stored on your device. Online Multiplayer sends some room and match information to our online service. LAN Multiplayer exchanges relevant match information among participating devices on the local network.

---

Local Multiplayer and LAN Multiplayer

Pass & Play allows multiple people to play on one device. Information entered for that match remains on that device.

LAN Multiplayer allows players on the same local Wi-Fi network or phone hotspot to join a shared game. To operate the match, relevant game information—such as player display names, avatars, turns, movement choices, board positions, property ownership, and game transactions—is exchanged between participating devices over the local network. The host device coordinates the match.

This information is shared with the other participants in that LAN match so that each device can display and update the same game. It is not uploaded to a Capital Control cloud game server as part of the LAN match.

Use a display name that you are comfortable sharing with the other people in your game. Do not enter sensitive personal information as a player name.

---

Online Multiplayer

Online Multiplayer lets you create or join a private room using an eight-character room code. You do not need an account, email address, phone number, or real name. You enter a display name for your seat; that name and the information needed to play are visible to other people in the same room.

The room code helps players find a room; it is not an account password or a player credential. Share it only with people you intend to invite. The game does not provide public matchmaking or in-game chat.

To create and run a room, the app sends your display name, room and seat identifiers, connection status, match settings, and game information—such as the player roster, turns, actions, properties, and results—to our online service hosted by Cloudflare Workers and Durable Objects. The service stores room information and the current game state in SQLite-backed storage and shares lobby and match information with players in that room over secure internet connections.

The app stores the room code, seat identifier, reconnection credential, display name, and host status for the saved room session in Android SecureStore. The room service stores a hash used to verify the reconnection credential, rather than the original credential.

Cloudflare receives technical network information, including your source IP address, when your device connects. The room directory temporarily stores the source IP address and recent request timestamps to help limit abuse. Invalid room-code attempts use a one-minute rate-limit window, and room-creation attempts use a ten-minute window. These rate-limit records are scheduled for cleanup after their applicable windows.

Cloudflare may also process or retain connection, security, and service information under its own terms and settings. Deleting game-room data does not necessarily delete separate Cloudflare infrastructure logs.

---

Advertising

The Android app includes Google Mobile Ads. Ad requests currently ask for non-personalized ads. This does not mean that no information is processed.

Google AdMob and its partners may process information such as device or advertising identifiers, IP address, app interactions, advertising events, and diagnostic information to provide, measure, and help protect advertising services. The information processed and the ads shown may depend on your device settings, location, and applicable Google services and settings.

Learn more: "Google Privacy Policy" (https://policies.google.com/privacy)

---

In-App Purchases

The app uses Google Play Billing for the one-time Remove Ads purchase. When you buy or restore this purchase, the app receives the product identifier, purchase status, and purchase token from Google Play on your device. The app checks purchase ownership with Google Play and uses the result to enable or restore the Remove Ads feature.

The app does not send the purchase token or payment information to the multiplayer service. Google Play processes payment and account information under its own terms and privacy policy.

---

Internet and Network Use

The app uses internet access for Online Multiplayer, advertising, and Google Play Billing.

Online Multiplayer connects to our Cloudflare-hosted service over secure internet connections. LAN Multiplayer uses local network communication to connect devices on the same Wi-Fi network or phone hotspot.

---

Data Sharing

We do not sell locally stored game data.

Online room and match information is sent to Cloudflare to operate the online service and is shared with the other players in that room so their devices can display the same game.

Advertising-related information may be processed by Google AdMob and its partners. Google Play handles in-app purchase processing, as described above.

---

Data Deletion

You can delete locally stored Capital Control: No Dice data at any time by:

- Clearing the app's storage through your Android device settings.
- Uninstalling Capital Control: No Dice from your device.

Clearing app storage or uninstalling the app may permanently remove locally saved player groups, preferences, match data, and saved online room credentials. Make sure you have anything you want to keep before doing so.

Uninstalling the app does not immediately delete server-side room records.

The host can use End Room to end a room and delete its room-session data, including player-seat records, match state, and action-deduplication records. Waiting rooms and active matches are also ended after 30 minutes without recorded room activity. While a match is active, non-host players cannot leave until the match ends; the host can end the room during a match.

When the last player leaves a completed match using Leave Room, the room metadata, player-seat records, match state, and action-deduplication records are deleted from server storage. The room's remaining connections are closed and its room code is marked as expired. An expired room-code record may remain for at least seven days and longer until cleanup is triggered.

There is no account deletion process because Online Multiplayer does not create user accounts.

For a privacy question or a request concerning an online room, contact primehealthsupport@gmail.com and include the room code if available. Do not send your reconnection credential.

Information processed by third-party services such as Google AdMob or Google Play is subject to those providers' own retention and deletion policies.

---

Data Security

We take reasonable measures to protect locally stored game information.

Online Multiplayer connections use secure HTTPS and WebSocket connections. The app stores room-session information in Android SecureStore, and the room service stores a hash of the reconnection credential rather than the original credential.

No method of electronic storage or transmission is 100% secure. When using LAN Multiplayer, connect only to Wi-Fi networks or hotspots you trust.

---

Children's Privacy

Capital Control: No Dice does not require players to create accounts or provide real names. Players should use nicknames and avoid entering personal or sensitive information.

Advertising services may apply their own age-related protections and requirements. The app's age suitability and advertising settings are also subject to the age group and audience declarations made for the app on Google Play.

---

Data Retention

Player names, saved groups, preferences, and local match data remain on your device until you delete them, clear the app's storage, or uninstall the app.

For online rooms, the service deletes room metadata, player-seat records, match state, and action-deduplication records when the host ends the room, when the room expires after 30 minutes without recorded room activity, or when the last player leaves a completed match.

Room activity that resets the timer includes creating or joining a room, leaving when allowed, starting a match, an accepted gameplay action, or a host movement-speed change. A WebSocket ping or reconnection by itself does not reset the timer.

After a room ends or expires, a room-code-only record containing the room code and basic lifecycle timestamps is kept for at least seven days. Cleanup runs when a later room-creation request reaches the cleanup step, so the record may remain longer. This record does not contain player display names or match state.

Rate-limit records containing source IP addresses and recent request timestamps are scheduled for cleanup after the applicable one-minute or ten-minute window.

The Worker configuration enables sampled Cloudflare Workers Logs and sets a 10% request sampling rate. Cloudflare's published default retention for Workers Logs is seven days. Other Cloudflare service, network, or security records may have separate settings and retention periods.

Information processed by third-party services such as Google AdMob and Google Play is subject to those providers' own retention policies.

---

Changes to This Policy

We may update this Privacy Policy when the app's features or privacy practices change. Any updates will be published on this page with a revised "Last updated" date.

---

Contact

If you have any questions about this Privacy Policy or Capital Control: No Dice, please contact:

Developer: Anupam Saxena

Email: "primehealthsupport@gmail.com" (mailto:primehealthsupport@gmail.com)
