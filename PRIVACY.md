# Privacy Policy for Crate

**Effective Date:** December 12, 2026  
**Application:** Crate (`com.crate.player`) — Web, iOS, and Android

Crate ("we," "our," or "us") respects your privacy. This Privacy Policy explains what information Crate handles when you use our web application, Progressive Web App (PWA), iOS app, and Android app, how that information is used, and how you can manage or delete it at any time.

---

## 1. Summary

- **No ads and no data selling:** Crate does not sell, rent, or trade your personal information, and does not include third-party advertising SDKs or cross-app tracking.
- **Account connections are optional and user-initiated:** You only connect external music or video accounts (such as Spotify, SoundCloud, YouTube, Apple Music, or TIDAL) when you explicitly sign in.
- **You stay in control:** You can disconnect any service, revoke access from that provider's account settings, or clear your local app data at any time.

---

## 2. Information Crate Accesses & Uses

Crate only accesses the minimum data required to provide music library browsing, playlist management, cross-platform transfer, and playback.

### A. Connected Music & Video Service Accounts
When you choose to sign in to a third-party service via OAuth or link a public profile/handle:
- **Account Identifiers & Profile Details:** Display name, username/handle, and profile avatar used solely to display your connected account inside Crate.
- **Playlists, Likes & Subscriptions:** Your playlists, tracks, saved creators, liked items, and (for YouTube) subscriptions or playlists so you can view, search, transfer, and play them inside Crate.
- **OAuth Access & Refresh Tokens:** Used solely to authenticate API requests to your connected streaming services on your behalf (such as loading playlists, creating/updating playlists you edit, or controlling Spotify Connect playback).

### B. Local App Data & Preferences
Stored locally on your device (in browser/WebView `localStorage` or local app storage) so your preferences persist across launches:
- Custom Crate playlists, liked tracks, saved SoundCloud creator playlists, and pinned favorite channels.
- Playback and audio settings (such as Equalizer bands, Bass Boost, Volume Normalization, Mono Audio, Playback Speed, Startup Volume, Autoplay Queue, and Light/Dark/System theme).
- Cached artwork and playback metadata for faster loading and responsive scrolling.

### C. Device & Accessibility Settings
- **iOS System Accessibility:** Crate automatically reads your device's local iOS accessibility state (such as VoiceOver, Larger Text / Dynamic Type, Differentiate Without Color, Bold Text, Increase Contrast, Reduce Motion, Reduce Transparency, and Button Shapes) strictly on-device to adapt the interface automatically. This state is **never transmitted to or stored on any server**.
- **Audio & Media Session Controls:** Crate uses system audio sessions (`AVAudioSession`, `MPNowPlayingInfoCenter`, `MPRemoteCommandCenter` on iOS; `MediaPlaybackService` and `MediaSessionCompat` on Android; Web Media Session API) solely to support background audio, lock-screen metadata, and Bluetooth/headphone controls.

---

## 3. Information Crate Does NOT Collect

Crate does **not** collect:
- Contacts, photos, camera, microphone recordings, or precise GPS/location data.
- Financial, billing, or payment card information.
- Third-party advertising identifiers (IDFA / AAID) or cross-app tracking profiles.
- Behavioral analytics sold or shared with data brokers.

---

## 4. How Data Is Stored & Protected

- **On-Device First:** Your settings, custom playlists, favorites, and session preferences are stored locally on your device.
- **Encrypted Transit:** All network communication between Crate, its backend API routes, and connected streaming services uses HTTPS/TLS encryption.
- **Short-Lived Server Proxying:** Certain API requests (such as OAuth token exchange or catalog/stream resolution) are routed through Crate's HTTPS backend strictly to complete the requested action and protect OAuth client credentials. We do not build marketing profiles from your listening history.

---

## 5. Third-Party Services

When you connect or stream content from external platforms, your use of those services is also governed by their respective privacy policies:
- **Spotify:** [https://www.spotify.com/legal/privacy-policy/](https://www.spotify.com/legal/privacy-policy/)
- **SoundCloud:** [https://soundcloud.com/pages/privacy](https://soundcloud.com/pages/privacy)
- **YouTube / Google:** [https://policies.google.com/privacy](https://policies.google.com/privacy)
- **Apple Music / Apple:** [https://www.apple.com/legal/privacy/](https://www.apple.com/legal/privacy/)
- **TIDAL:** [https://tidal.com/privacy](https://tidal.com/privacy)

Crate's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

---

## 6. Your Rights, Disconnecting Accounts & Data Deletion

You can manage or delete your data at any time:
1. **Disconnect a Service in Crate:** Open **All Services** (or the service tab) in Crate and select **Sign Out** / **Disconnect**. This clears the active session and tokens in Crate.
2. **Revoke Access at the Provider:** You may also revoke Crate's permissions directly from your Spotify, Google/YouTube, SoundCloud, Apple Music, or TIDAL account security settings.
3. **Delete All Local Data:** Uninstall the Crate app on iOS/Android, or clear site data for Crate in your browser settings.

---

## 7. Children's Privacy

Crate is not directed to children under the age of 13 (or the minimum age required by applicable law in your jurisdiction), and we do not knowingly collect personal information from children.

---

## 8. Changes to This Privacy Policy

We may update this Privacy Policy from time to time as Crate adds new features or platforms. Any updates will be reflected by the "Effective Date" at the top of this document.

---

## 9. Contact & Support

If you have questions about this Privacy Policy, your data, or would like to request assistance, please reach out via:
- **Support & Documentation:** [README.md](./README.md)
- **Email:** [haitheman3@gmail.com](mailto:haitheman3@gmail.com)
