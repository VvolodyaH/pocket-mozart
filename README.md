<div align="center">

# Pocket Mozart

A little Mozart for your Android home screen.

[**Get the APK · HTML download page**](https://github.com/VvolodyaH/pocket-mozart/raw/refs/heads/main/downloads/Pocket-Mozart.html) · [Verify the download](downloads/SHA256SUMS.txt)

<img src="art/mozart-preview.gif" width="800" alt="Pocket Mozart playing piano and violin, conducting, and playing the flute">

**Android 8.0+** · **2.9.0-beta.3** · **21.6 MiB** · **English**

</div>

Mozart lives inside a transparent, resizable widget. He walks across his little stage, studies a score, plays the violin and occasionally falls asleep. All 26 activities share the same chibi character, from his powdered curls to his buckled shoes.

## Put Mozart on your home screen

1. Download **Pocket-Mozart.html** using the link above. Open the saved file in Chrome, tap **Prepare APK** and then **Save APK**. Open **Pocket-Mozart-2.9-beta.3.apk** to install it.
2. Open **Pocket Mozart Beta**, tap **Add Mozart to home** and confirm placement. You can also find him in your launcher's **Widgets** menu.
3. Press and hold the widget, then drag its edges to give Mozart more room.

## Make it yours

- **Size and pace** — Choose how big Mozart looks and how quickly he moves.
- **Lock widget taps** — Keep the widget from opening the app by accident. Use the app icon to change settings.
- **Energy saving** — Reduce the animation frame rate.
- **Special dates** — Celebrate Mozart's birthday on January 27 and discover tributes to his operas.

Your wallpaper stays in place. The widget needs no internet connection, accessibility service or overlay permission.

## Package details

The signed APK is distributed as `it.mozart.pocket.beta` (version code 14). It installs independently of apps with other package IDs. The development files in this repository do not reproduce the signed binary.

The download page combines two files hosted here and checks their SHA-256 digest locally. To assemble the same APK from a clone on Linux, run

```sh
cd downloads
cat widget/part-1 widget/part-2 > Pocket-Mozart-2.9-beta.3.apk
sha256sum -c SHA256SUMS.txt
```

**Signing certificate SHA-256**

`890cf38a83f11d56abea0b60f65b3af99318def19864a6143575b5624c6bc871`
