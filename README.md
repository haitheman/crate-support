# Crate — Unified Music Library & Player

**Crate** (`com.crate.player`) is a unified music library, playlist manager, and media player for **iOS**, **Android**, and the **Web (PWA)**. Browse, organize, transfer, and play tracks across **Spotify**, **SoundCloud**, **YouTube**, **Apple Music**, and **TIDAL** in one clean workspace.

- **Privacy Policy:** [PRIVACY.md](./PRIVACY.md)
- **Mobile Release & Signing Guide:** [MOBILE_RELEASE_GUIDE.md](./MOBILE_RELEASE_GUIDE.md)

---

## Features

- **Unified Library & Service Workspaces:** Dedicated views for **Spotify**, **SoundCloud** (Home, Feed, Search, Library), **YouTube** (16:9 player, Subscriptions, Favorites, Playlists, History), **Apple Music**, **TIDAL**, and local **Crate** playlists.
- **Interactive Players:**
  - Full-screen artwork player with swipe gestures, queue management, and Spotify Connect device switching.
  - SoundCloud full-bleed artwork player with an interactive scrubbing waveform, tap-to-pause artwork controls, and live elapsed/remaining timecodes.
- **Background Audio & Lock-Screen Controls:** Native OS audio sessions (`AVAudioSession`, `MPNowPlayingInfoCenter`, `MPRemoteCommandCenter` on iOS; `MediaPlaybackService` & `MediaSessionCompat` on Android) for continuous playback, lock-screen controls, and Bluetooth/headphone buttons.
- **Live Audio Controls:** Built-in 5-band Equalizer, Bass Boost, Volume Normalization, Mono Audio, Playback Speed, Startup Volume, Autoplay Queue, and Light/Dark/System theme settings.
- **Automatic iOS Accessibility Support:** Works out of the box with native iPhone accessibility settings — no in-app toggle required:
  - **VoiceOver** (automatic spoken announcements, accessible player controls, and landmarks)
  - **Voice Control** (clean spoken action names like *Play*, *Pause*, *Next track*, *Previous track*, *Like*, *Shuffle*, *Repeat*, *Queue*)
  - **Larger Text (Dynamic Type)** & **Bold Text**
  - **Differentiate Without Color**, **Increase Contrast**, **Reduce Motion**, **Reduce Transparency**, and **Button Shapes**

---

## Support & Help

Need help with Crate on iOS, Android, or Web? Use the troubleshooting tips below or contact us directly.

### Contact Support
- **Email:** [haitheman3@gmail.com](mailto:haitheman3@gmail.com)
- **Bug Reports & Feature Requests:** Open an issue in this repository with your device model, OS version, and steps to reproduce.

### Common Troubleshooting

**1. A streaming service won't sign in or playlists aren't syncing**
- Open **All Services** inside Crate, tap **Sign Out** / **Disconnect**, and sign back in to refresh your OAuth session.
- Confirm you have an active internet connection and that popups/redirects aren't blocked by a content blocker.

**2. Spotify playback controls or full-track playback**
- Make sure your Spotify account is connected in **All Services**.
- On Spotify Connect, open the **Devices** menu in the player bar to pick your active speaker, phone, or web player.

**3. SoundCloud playback on iOS**
- Tap a track directly to start playback. If audio pauses after switching apps, tap **Play** on the artwork or lock screen to resume the iOS audio session.
- Saved creator profiles and imported SoundCloud sets remain persisted in your SoundCloud Library across restarts.

**4. Accessibility features on iPhone**
- Turn on **VoiceOver**, **Voice Control**, **Larger Text**, or **Differentiate Without Color** in your iPhone's **Settings → Accessibility**. Crate detects and applies them automatically.

**5. Clearing app data**
- Disconnect any service under **All Services**, or uninstall the app / clear browser site data to remove all locally stored playlists and settings.

---

## Platform Support

| Platform | Support |
| --- | --- |
| **iOS** | Native Capacitor app (`com.crate.player`) with background audio, lock-screen controls, and live iOS Accessibility bridge |
| **Android** | Native Capacitor app (`com.crate.player`) with foreground media service and MediaSession controls |
| **Web / PWA** | Modern Safari, Chrome, Edge, and Firefox with installable Home Screen PWA support |

---

## Local Development

```bash
# Install dependencies
npm install

# Run local development server (Express + Vite on port 3000)
npm run dev

# Type-check and build for production
npm run lint
npm run build

# Sync web build to native Capacitor shells
npm run cap:sync
```

See [MOBILE_RELEASE_GUIDE.md](./MOBILE_RELEASE_GUIDE.md) for Android APK and iOS TestFlight cloud build configuration.

---

## Privacy

Crate does not sell your data or run third-party ad trackers. Read the full policy in [PRIVACY.md](./PRIVACY.md).
