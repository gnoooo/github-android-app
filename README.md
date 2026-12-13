# GitHub

GitHub's website in an Android app of its own, under an icon that Nothing's
themed icons can recolor.

- Reopening the app returns to the page left open; if Android closed it meanwhile,
  it reopens the last page.
- Back goes back a page; from the first one it leaves the app as it is.
- Follows the system's dark mode, with no white flash on launch in dark mode.
- github.com links from other apps can open here; other sites open in the browser,
  as do downloads.
- Files can be attached to issues and comments.

Built without Gradle, with the Android SDK's build tools (36.1.0) and a JDK:

```bash
./build.sh install
```

The package is `local.github.launcher`, from the launcher this app replaced, so the
update kept its icon on the home screen.
