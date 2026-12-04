# Check Venue — TWA

APK Trusted Web Activity untuk aplikasi web **Check Venue**
(`https://lotus-garden-hotel.github.io/BEO/venue`), Lotus Garden by WH.

TWA membuka Chrome asli secara fullscreen, jadi login Google (Firebase)
berjalan normal — tidak seperti WebView tertanam yang bisa ditolak Google.

- Package: `com.lotus.venue`
- Min SDK 26, target SDK 34
- Build: GitHub Actions (`.github/workflows/build.yml`), signing dari Secrets:
  `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`
- Verifikasi kepemilikan (menghilangkan address bar): `assetlinks.json`
  di repo BEO pada `.well-known/assetlinks.json` berisi SHA-256 fingerprint
  keystore rilis.

## Rilis

Naikkan `versionCode`/`versionName` di `app/build.gradle.kts`, perbarui
`CHANGELOG.md`, push — workflow membangun APK dan menerbitkan GitHub Release.
