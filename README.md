# GitHub for Android, the website way

GitHub's full website in an Android app of its own: the same github.com you use on
a computer, with its own icon on the home screen, that themed icons (Nothing's
included) can recolor.

## Why

There were already three ways to use GitHub on Android, and none of them fit:

- **The official app** from the Play Store is a different product from the
  website: a lot of what github.com does on a computer is missing or works
  differently there.
- **github.com in Chrome** gets the website, but mixed in with every other tab:
  you have to find it again among them, links from other apps land somewhere in
  the browser, and GitHub never feels like an app.
- **Installing github.com as a web app** from Chrome (*Add to home screen*) comes
  close, but stays a browser shortcut, with a web app's limits: the icon is the
  one Chrome generates and the system can't theme it, github.com links from other
  apps don't open in it, and how it behaves when reopened or on Back is up to
  Chrome.

This app is the website, in an app of its own, that behaves like one.

## Born from git-graph

It started with [git-graph](https://github.com/gnoooo/git-graph), my fork of
[orrnithogalum/git-graph](https://github.com/orrnithogalum/git-graph), a home
screen widget for your GitHub contribution graph, to which the fork added an
overview of pull requests, issues, notifications and CI. Tapping an item there
had to open it somewhere, and neither the official app nor Chrome was the right
place: this app is where those links now open, when it's installed.

## What it does

- **Picks up where you left off**: reopening the app returns to the page left
  open. If Android closed it meanwhile, it reopens the last page.
- **Back works like an app's**: Back goes back a page. From the first one it
  leaves the app as it is.
- **Dark mode**: it follows the system's, without a white flash on launch.
- **Links**: github.com links from other apps can open here (see below). Other
  sites open in your browser, as do downloads.
- **Uploads**: files can be attached to issues, pull requests and comments.
- **Themed icon**: a monochrome layer lets the launcher recolor the icon.

Signing in is GitHub's own sign-in page, and the session stays in the app.

### Opening github.com links here

Android only sends a site's links to an app on its own when the site vouches for
that app, which github.com doesn't do for this one. To have github.com links open
here, go to *Settings → Apps → GitHub → Open by default*, turn on *Open supported
links*, and add `github.com`. git-graph doesn't need this: it hands its links to
the app directly.

## Building

The app is a single Java activity around a WebView, about 180 lines, with no
dependencies. It is built without Gradle, using only the Android SDK's build tools
(36.1.0) and a JDK 17 or later:

```bash
./build.sh
```

The APK is `build/github.apk`, signed with your debug key. To build it and install
it on a phone connected with adb:

```bash
./build.sh install
```

The SDK is looked for in `$ANDROID_HOME`, or `~/Android/Sdk` by default. The app
needs Android 10 (API 29) or later.

### Package name

The package is `local.github.launcher`: the app replaced an earlier launcher that
only opened github.com, and kept its package so that updating it kept the icon on
the home screen. It is also the package git-graph looks for to open its links here.

## Layout

| Path | What it is |
| --- | --- |
| `src/local/github/launcher/MainActivity.java` | The whole app: the WebView and its behavior |
| `AndroidManifest.xml` | The activity, the launcher entry and the github.com link filter |
| `res/` | Icon layers and the light and dark themes |
| `build.sh` | The Gradle-free build |

GitHub is a trademark of GitHub, Inc. This is an unofficial project that shows
github.com in a WebView. It isn't affiliated with or endorsed by GitHub.

## License

MIT, see [LICENSE](LICENSE).
