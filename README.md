<div align="center">

# CBSCode for Mac

**Run your AI coding lanes on your own Mac.**

[Website](https://cbscode.com) · [Documentation](https://cbscode.com/docs/) · [Release notes](https://cbscode.com/changelog/) · [Security & data](https://cbscode.com/security/) · [Report a problem](https://github.com/cbs-code/cbscode-agent-macos/issues/new/choose)

</div>

CBSCode gives you AI coding agents, called **lanes**, that work on your real repositories. You tell them what you need, follow their work, and approve the risky steps in one web panel. On a Mac, CBSCode is an app in the menu bar. It sets up a small Linux machine of its own, and your lanes work inside it. You don't need to know Linux.

This page is for downloads, help, and reports. It doesn't hold the app's source code: CBSCode is proprietary software ([license](#license)).

**On another system?** [CBSCode for Windows](https://github.com/cbs-code/cbscode-agent-windows) · [The CBSCode agent for Linux](https://github.com/cbs-code/cbscode-agent)

## What you need

- A Mac with Apple silicon (M1 or later) and macOS 13 or later
- 8 GB of memory (16 GB is better) and 20 GB of free disk space
- A CBSCode organization. If you don't have one, start at [cbscode.com](https://cbscode.com)

## Install

1. In the panel, open **Settings › Machines** and select **Add a machine**. Choose **Mac**, then **Download for Mac**.
2. Open the file and follow the installer. The app is signed by CBSAlgo Inc. and checked by Apple.
3. CBSCode appears in the menu bar at the top right of the screen. It sets up its Linux machine, which takes about five minutes.
4. When its menu says *Not connected yet*, select **Show my key** in the panel. Then choose **Connect to CBSCode…** in the menu and paste the key. The key works once, for 15 minutes.

You can also download the newest app directly: [CBSCode.pkg](https://get.cbscode.com/CBSCode.pkg). You still need the key from the panel to connect it.

## What lanes can reach on your Mac

- **Your files:** only the folders you share, and only for the lanes you choose. To share one, choose **Share a folder…** in the app's menu. Lanes work on the files themselves, not on a copy, so share a folder that's in Git or that you have a backup of.
- **Your Mac itself:** nothing else. Lanes can't connect to it or to programs that listen only on it. They use Linux programs, so they can't run Xcode.
- **Other computers in your network:** only after you approve each one.
- **The internet:** yes.

## What leaves your Mac

Lane chat leaves your Mac in full, including code that appears in it, so that the panel can show it. So do the status and a short summary of larger jobs, and the machine's status. Before anything leaves, the agent masks the values in your vault and known token formats.

Your keys and passwords stay in a vault inside the app's Linux machine, and we can't open it. We hold no copy of your repositories unless you keep them in CBSCode Git or on a CBSCode cloud machine. CBSCode is not end-to-end encrypted. The full picture, with the limits of each protection, is on [Security & data](https://cbscode.com/security/).

## Updates and release notes

The agent inside the Linux machine updates itself, and it installs only releases signed with our keys. The app itself changes rarely. When there's a new version, its menu shows **Download version … of the app**. What's new is in the [release notes](https://cbscode.com/changelog/).

## Remove it

Open the app's menu and choose **Remove CBSCode from this Mac…**. The app disconnects your Mac from CBSCode and deletes its Linux machine with everything in it, so push any work you want to keep first. Your own files stay as they are.

## Get help and report a problem

- **The app says it couldn't start its machine:** check your internet connection. The app tries again by itself.
- **You don't see the app:** look in the menu bar at the top right of the screen.
- **Something else is wrong:** [open an issue](https://github.com/cbs-code/cbscode-agent-macos/issues/new/choose).
- **Your account, your organization, or a payment:** write to **support@cbscode.com**.

Issues are public. Never post keys, tokens, passwords, one-time keys, or private host names.

## Report a security issue

Write to **security@cbscode.com**, never in a public issue. [SECURITY.md](SECURITY.md) says what to send.

## License

© 2027 CBSAlgo Inc. All rights reserved. Use is subject to CBSCode's [Terms of Service](https://cbscode.com/terms/). The app includes third-party software under its own licenses: see [NOTICE](NOTICE).
