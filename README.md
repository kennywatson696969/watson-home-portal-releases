# Watson Home for Meta Portal

**Community build 0.3.19** · [Download the signed APK](https://github.com/kennywatson696969/watson-home-portal-releases/releases/download/v0.3.19/Watson-Home-Portal-0.3.19.apk) · [Verify the download](https://github.com/kennywatson696969/watson-home-portal-releases/releases/download/v0.3.19/SHA256SUMS.txt)

Use **your own Muse account** on a Portal. Say “Hey Muse”, wait for the glow to turn teal and start a conversation. The board includes chores, reminders, shopping, calendar, timers, a night clock and UK weather. No Muse account, SDK token, family records or enrolled people are supplied.

This is an independent experimental app for personal use. Meta has not made or endorsed it. This repository contains the installer and instructions. Use only on a Portal you own or administer.

## Before you start

- The original build was used on a first-generation Meta Portal running Android 10. This separately signed public package has been built and inspected but has not been tested on a physical Portal. Requires 64-bit ARM Android, API 28 or higher, USB debugging, a microphone, Wi-Fi and Bluetooth LE advertising for pairing. Compatibility with other models is unknown.
- You need your own eligible Muse account, a device running the Muse app signed into that account and your own [Muse Gadget SDK token](https://gadgets.muse.ai/settings/sdk-tokens). Read the [Muse token terms](https://gadgets.muse.ai/sdk-terms) and the data notes below **before pairing**. Never share a token or send it to the publisher.
- Use an adult-controlled account intended for the room. Anyone nearby can speak to the paired assistant, hear responses or see the screen. There is no reliable speaker authentication or parental lock. Keep sensitive accounts, files and consequential actions away from shared access.

## Install from a computer

1. Download the APK and SHA256SUMS.txt using the links above. In Windows PowerShell run `Get-FileHash .\Watson-Home-Portal-0.3.19.apk -Algorithm SHA256`. Compare the full digest with the checksums file. Stop if they differ.
2. Install [Android SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools). On the Portal, enable ADB in Settings → Debug if available. Connect a USB data cable to a trusted computer and approve that computer on the Portal.
3. Open a terminal with `adb` on your PATH in the download folder. Run `adb devices -l`. Replace `YOUR_SERIAL` below with the serial of your authorised Portal.

```text
adb -s YOUR_SERIAL install -r Watson-Home-Portal-0.3.19.apk
adb -s YOUR_SERIAL shell am start -n com.watsonhome.portal/.MainActivity
```

4. You can also launch Watson Home from the app list. Keep the original home screen while testing. If Android asks for a default launcher, choose the existing launcher or use a one-time choice. Turn USB debugging off when you finish.

If Android reports a signature conflict, stop. This public build uses a dedicated signing key and cannot update a development build signed with another key. Uninstalling or clearing data erases local records and pairing. Do not do either just to troubleshoot an update.

## Pair your own Muse

1. On trusted home Wi-Fi, turn on Bluetooth on both devices. On the Portal open **Settings → Household Muse pairing**. Enter your own SDK token privately in the masked field and tap **Start pairing**.
2. In the Muse mobile app, open **Settings → Devices**, enable Developer mode if required, then choose **Add Device**. Match the exact MuseGadget name shown on the Portal. Pair in private because nearby devices could try to connect. The Portal temporarily changes its Bluetooth name. If prompted, select its current network.
3. Verify the intended account and device before enabling voice. Cancel if the device name or account is wrong. If the account name is unavailable, check the device list in your Muse app. Do not rely on the display name alone.
4. On the board use **Settings → Test Hey Muse locally** to test recognition without a call. Allow the microphone if desired. Say **Hey Muse** on its own. The local test stops after detection or timeout.
5. Tap **Mic off → Enable** for live wake. Say “Hey Muse”, pause for teal and then ask your question. **Call Muse** starts a live call by touch. **Ask once** submits a voice note to your Muse chat after a pause. Speech may follow the text reply by several seconds. **End call** ends a call. **Mute mic** also disables wake.

If Muse is asleep, open your Muse app and try again. Gadget access can depend on service availability. If wake is unreliable, try the classic detector and standard microphone under Voice settings. Keep the board in front. A competing assistant or the hardware privacy switch can prevent audio input. The board may stay connected behind another app, but wake detection pauses. Continuous availability, multiple rooms and independent operation after signing out of the mobile app are unverified.

## Data and permissions

- **Internet and Bluetooth.** The Portal pairs through Bluetooth and communicates directly with Muse over the network. Pairing credentials are kept in private app storage. There is no publisher-operated account relay. The paired account may retain chat, voice notes, photos and other submitted data under its own policies.
- **Microphone.** Local wake detection starts only when enabled. Live call audio goes to Muse. Ask once sends a voice note. The wake setting can persist and resume when the board returns to the foreground. Inform everyone in the room. Use Mute mic and the hardware switch when needed.
- **Camera and people.** Optional, off initially. Leave the camera permission denied if you only want voice. When enabled, the board can process frames, recognise enrolled people and let the paired Muse request a photo that is uploaded to Muse. Enrol only with informed consent, and obtain parental consent for children. Recognition patterns stay on the device. Names, presence, notifications and requested photos may reach Muse. A match is never authority to approve a transaction or reveal private information. Switch the camera off when visitors are present.
- **Household data.** The board stores lists, preferences and schedules locally. It sends messages and updates to the paired Muse, including automatic calendar, bin and notification requests. These can appear in chat. Muse can change board items and display pages, photos or websites. External websites receive normal web requests. Use caution with personal information and external links. Device lists are not automatically synchronised across Portals.
- **Weather and other services.** When weather is configured, [Open-Meteo](https://open-meteo.com/) receives the town or postcode area, approximate coordinates and network address. Weather data is rounded and summarised under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Calendar and other connectors depend on your Muse settings. Review consent cards on your own trusted device. No Spotify playback guarantee. Timers depend on the app running.
- **Disconnect.** Mute the microphone, turn off the camera and unpair in Settings → Household Muse pairing. Remove the device from Muse and revoke the token in your SDK settings. Before handing on the Portal, remove local data after saving anything you need. Clearing local data does not delete chat history held by Muse.

## Build and attribution

Package `com.watsonhome.portal` · version 0.3.19 (23) · arm64-v8a · signed release APK. The installer is a standalone app, not replacement firmware. The development signing key, public-release private key, source history and user data are not distributed.

Based on [Hey Muse for Portal](https://github.com/pgodlews/hey-muse-portal/tree/120c2f6f06fa35dce6ed97a0ca388199b4a26940) and code derived from the [Muse Gadget SDK](https://github.com/meta/muse-gadget-sdk). Includes modifications for Android audio, pairing, wake detection, spoken replies and household board commands. See [third-party notices](THIRD-PARTY-NOTICES.txt) and the licences inside the APK. Do not post credentials, photos, device identifiers or household conversations in support requests.
