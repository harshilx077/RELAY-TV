# Relay TV

An unofficial Telegram client for LG webOS TVs. Browse chats and play videos you can access in Telegram directly on the TV, without screen mirroring. Supported videos play without a PC; the optional PC media helper supports additional formats and embedded text subtitles.

## Download and install

1. Open [GitHub Releases](https://github.com/harshilx077/RELAY-TV/releases) and choose a version. Under **Assets**, download the `.ipk`. If an older release puts the IPK in a ZIP, extract it first. GitHub’s automatic **Source code** downloads are not installers.
2. Enable [Developer Mode](https://webostv.developer.lge.com/develop/getting-started/developer-mode-app) on your LG TV and connect the TV to webOS Dev Manager on your computer.
3. Close any running copy of Relay TV, install the IPK through webOS Dev Manager, then open Relay TV from the TV home screen.

## Sign in and watch

- Get your own API ID and API hash from [Telegram’s API development tools](https://my.telegram.org/apps) and enter them in Relay TV. Scan the sign-in QR using **Telegram → Settings → Devices → Link Desktop Device** on your phone.
- Open a chat and choose a video. Use **OK** to pause or resume and the arrow keys to seek.
- On v1.3.2, if a video plays without sound, try **Blue → Direct stereo · TV**. If that doesn’t work well, select **Fix sound on TV · Stereo** for AAC stereo. Both options downmix to stereo.

## Compatibility and privacy

Playback depends on your TV, the file’s codecs and bitrate, and your connection. High-bitrate files can still buffer, and 4K playback is not guaranteed. Relay TV does not host media. Only stream content you have permission to use.

Anyone with access to the TV can use a saved Telegram session. Sign out on shared TVs, or revoke the session from **Telegram → Settings → Devices** on your phone. Never share your API hash, login codes, sign-in QR, or private chat details.

## Report a problem

[Open an issue](https://github.com/harshilx077/RELAY-TV/issues/new) with your TV model, webOS version, Relay TV version, and what happened. For playback issues, include the codecs and audio mode if you know them. Don’t attach private media or credentials.

Relay TV is independent of Telegram and LG Electronics. See the release assets for matching source bundles and bundled third-party notices where provided.
