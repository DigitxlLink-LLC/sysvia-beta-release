<p align="center">
<img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/hero.webp" alt="Sysvia. One desktop across every machine. Sync files and use one keyboard, mouse, and clipboard across your computers, privately, over your local network." width="100%">
</p>

<p align="center">
<a href="https://github.com/DigitxlLink-LLC/sysvia-beta-release/releases/latest"><img alt="Latest published release" src="https://img.shields.io/github/v/release/DigitxlLink-LLC/sysvia-beta-release?display_name=tag&style=flat-square&color=8f9cff&label=published"></a>
<img alt="Pre-release software" src="https://img.shields.io/badge/status-pre--release-8f9cff?style=flat-square">
<img alt="Platforms: Windows and macOS" src="https://img.shields.io/badge/platforms-Windows%20%C2%B7%20macOS-1f2937?style=flat-square">
<img alt="For licensed members" src="https://img.shields.io/badge/for-licensed%20members-1f2937?style=flat-square">
<a href="https://discord.gg/CjT8cNeh5h"><img alt="Join the Sysvia Discord" src="https://img.shields.io/badge/community-Discord-5865F2?style=flat-square&amp;logo=discord&amp;logoColor=white"></a>
</p>

<p align="center">
<a href="#roadmap">Roadmap</a>
&nbsp;&middot;&nbsp;
<a href="#join-the-beta">Join the beta</a>
&nbsp;&middot;&nbsp;
<a href="#install"><b>Download</b></a>
&nbsp;&middot;&nbsp;
<a href="#sysvia-300-beta-2">3.0 Beta 2</a>
&nbsp;&middot;&nbsp;
<a href="#see-it-in-action">See it in action</a>
&nbsp;&middot;&nbsp;
<a href="#report-a-problem">Report a problem</a>
&nbsp;&middot;&nbsp;
<a href="#leave-the-beta">Leave the beta</a>
&nbsp;&middot;&nbsp;
<a href="https://discord.gg/CjT8cNeh5h">Join Discord</a>
</p>

# Sysvia Beta

This is where upcoming versions of [Sysvia](https://getsysvia.com) land first. Beta testers get new builds before the public release, tell us what breaks, and help decide what ships. If you want the stable app, the [public releases](https://github.com/DigitxlLink-LLC/sysvia-release/releases/latest) are the place to go.

> [!WARNING]
> Beta builds are unfinished. They can be unstable, change without notice, or lose data. Sysvia syncs and overwrites files, so keep a backup of anything you cannot afford to lose, and think twice before putting a beta on the computer you depend on for important work.

## Install

You only need the files below for a computer that does not have Sysvia yet, or if you would rather install a beta by hand. Otherwise, join the beta in the app and let it update itself.

**Latest beta: 3.0.0-beta.2**

| Computer | Installer |
| --- | --- |
| Windows x64 | [Sysvia-3.0.0-beta.2-win-x64.exe](https://github.com/DigitxlLink-LLC/sysvia-beta-release/releases/download/v3.0.0-beta.2/Sysvia-3.0.0-beta.2-win-x64.exe) |
| Mac with Apple silicon | [Sysvia-3.0.0-beta.2-mac-arm64.dmg](https://github.com/DigitxlLink-LLC/sysvia-beta-release/releases/download/v3.0.0-beta.2/Sysvia-3.0.0-beta.2-mac-arm64.dmg) |
| Mac with an Intel processor | [Sysvia-3.0.0-beta.2-mac-x64.dmg](https://github.com/DigitxlLink-LLC/sysvia-beta-release/releases/download/v3.0.0-beta.2/Sysvia-3.0.0-beta.2-mac-x64.dmg) |

Linux installers are listed in the [public release README](https://github.com/DigitxlLink-LLC/sysvia-release#install).

You still sign in with your Sysvia account, and the app only keeps updating from this repository while you are a beta tester. Installing a beta by hand without joining means the next update comes from the public releases.

**Windows.** Run the installer. It installs per machine, asks for a directory (default `C:\Program Files\Sysvia`), and adds Start menu and desktop shortcuts. It also adds Windows Firewall allow rules for Sysvia's two background services. Uninstalling removes the rules and leaves your folders and settings alone.

**macOS.** Open the `.dmg` and drag Sysvia into Applications. The app is signed and notarized by Apple. On first launch macOS asks for Local Network access, and keyboard and mouse sharing needs the permissions listed under [macOS permissions](#macos-permissions). Not sure which Mac you have? Apple menu, then About This Mac: "Chip" says Apple M1 or similar, "Processor" says Intel.

Create an account at [getsysvia.com](https://getsysvia.com) and sign in to Sysvia on each computer.

## Sysvia 3.0.0 Beta 2

> [!NOTE]
> **3.0.0-beta.2 is available now.** It includes everything in beta 1. Lock screen access is still experimental, so try it on a test PC.

<p align="center">
<img src="media/release-3.0.0-beta.2-banner.jpg" alt="Sysvia 3.0.0 Beta 2. Copy and paste through a remote screen, and relay data." width="100%">
</p>

**Copy and paste through a remote screen.** Copy text on the computer you are looking at and paste it on yours, or the other way round, wherever the two computers are. It works when you can control the screen, with **Clipboard sharing** on (under **Input sharing**) on both computers. Text only, up to 1 MB.

<img src="media/release-3.0.0-beta.2-remote-clipboard.svg" alt="Text copied on one computer is pasted on the other through the remote screen." width="100%">

**See how much relay data you have left.** For accounts with relay data, which carries connections between computers that cannot reach each other directly, **Settings** shows what is left, the top bar shows it once three quarters is used, and you are notified at half, at three quarters, at 90% and when it is used up. Direct connections, such as on your own network, use none of it.

<img src="media/release-3.0.0-beta.2-relay-data.svg" alt="Settings shows how much relay data is left, with warnings as it runs out." width="100%">

**A remote screen that stops or drops.** If a screen you are watching loses its connection, Sysvia connects again by itself, up to three times. It does not reconnect after you press **Disconnect** or after the other computer stops sharing. Two ways the picture could stop updating while clicks and typing still got through are fixed.

**Also from 2.4.6.** A first start in one set of steps with the language chosen on the sign-in screen, Traditional Chinese (繁體中文), clearer sign-up and password reset, and monitors left behind by the Windows virtual display driver are taken off your desktop.

Put every computer on this beta, then quit Sysvia fully on each and open it again. [3.0.0-beta.2 release notes](https://github.com/DigitxlLink-LLC/sysvia-beta-release/releases/tag/v3.0.0-beta.2) &middot; [All beta releases](https://github.com/DigitxlLink-LLC/sysvia-beta-release/releases)

## Sysvia 3.0.0 Beta 1

> [!NOTE]
> **Lock screen access arrived in 3.0.0-beta.1 and is still experimental,** so try it on a test PC.

<p align="center">
<img src="media/release-3.0.0-beta.1-banner.jpg" alt="Sysvia 3.0.0 Beta 1. Windows lock screen access." width="100%">
</p>

The first 3.0 beta introduces **experimental Windows lock screen access**. View the lock screen from a computer you approve and sign in remotely if you've also allowed that computer to control the PC.

<img src="media/release-3.0.0-beta.1-windows-lock-screen.svg" alt="Enable lock screen access on the Windows PC and choose the connecting computer in Remote settings." width="100%">

On a Mac, **Control-click** sends a right-click in the remote screen viewer. **Command** acts as **Control** when the remote computer runs Windows or Linux.

<img src="media/release-3.0.0-beta.1-mac-remote-input.svg" alt="Control-click sends a right-click. Command acts as Control on a remote Windows or Linux computer." width="100%">

The beta builds are for Windows x64 and macOS on Apple silicon and Intel. Use the same beta on the computers you test together. [3.0.0-beta.1 release notes](https://github.com/DigitxlLink-LLC/sysvia-beta-release/releases/tag/v3.0.0-beta.1) &middot; [All beta releases](https://github.com/DigitxlLink-LLC/sysvia-beta-release/releases)

## Roadmap

**Sysvia 3.0: your computers, from anywhere.** Sysvia already shares your keyboard, mouse, files and screens across your computers. 3.0 is about reaching them from wherever you are, on more of your devices.

| Goal | What you will be able to do | Status |
| --- | --- | --- |
| **Access from anywhere** | Get to your Windows PC even when nobody is signed in: wake it, see the sign-in screen, log in and work. | In progress |
| **TVs as monitors** | Stream to a TV and use it as one more monitor for your computer. | Planned |
| **Your phone** | See and control your PC from your phone, wherever you are. | Planned |
| **Your files on the go** | Browse, open and sync your computers' files from your phone. | Planned |

Windows lock screen access is the first part of this roadmap in testing. The remaining items are planned. Tell us what matters most to you on the [feedback page](https://getsysvia.com/feedback).

## Join the beta

The beta is open to members with an active Sysvia license. It is opt-in and it is one setting:

1. Sign in to Sysvia, open **Settings**, then **Updates**, and find **Beta program**. You can also use **Account**, then **Beta program**, on the website at [getsysvia.com](https://getsysvia.com/dashboard).
2. Read the [Beta Program Terms](https://getsysvia.com/beta-terms) and tick the box.
3. Choose **Join the beta**.

The app now looks for new builds in this repository instead of the public one, so the next beta arrives the way any update does. You do not need to download anything by hand. Your computers stay paired and your folders stay as they are.

**Your badge.** Beta testers get a **Beta tester** badge on their profile, in the app and on the website. It follows your account, so it shows on every computer you sign in on.

**Perks.** Testers also get priority access to discounts and offers on future releases. Perks are a thank-you and can change, so see the [terms](https://getsysvia.com/beta-terms) for what is promised.

## What to expect

- **Updates.** The app checks this repository a few seconds after launch, every ten minutes while it is running, and when you come back to its window or wake the computer. A new beta shows up as an update like any other.
- **Versions.** Betas are numbered ahead of the release they lead up to, such as `3.0.0-beta.1`, then `3.0.0-beta.2`. When the public `3.0.0` ships, it counts as newer than every beta of it and you are moved onto it.
- **Public releases too.** Every public release is also published here, so testers are never left behind on an old beta.
- **Release notes.** Each beta lists what changed and what we most want tested. Read it before you update.
- **Computers on different versions.** Keep every computer on the same beta where you can. A beta can change how computers talk to each other, so a computer on an older version may not sync with one on a newer beta.
- **No promises.** A beta feature may change, be pulled, or never ship.

## Report a problem

You are here to find bugs, so tell us when you hit one.

- **In the app.** Open **Advanced**, then **Maintenance**, and export a support bundle. It collects logs and a redacted configuration, and it is the most useful thing you can send. Email it to [support@getsysvia.com](mailto:support@getsysvia.com).
- **On Discord.** Share beta feedback and discuss what you tested. [Join the Sysvia Discord](https://discord.gg/CjT8cNeh5h)
- **On the website.** Use the [feedback page](https://getsysvia.com/feedback) for ideas and anything that is not a bug.
- **What to include.** The beta number (**Settings**, then **Updates**), your operating system, what you did, what you expected, and what happened instead. If two computers were involved, say which was which.

Bug reports, feedback and suggestions may be used to improve Sysvia, as the [terms](https://getsysvia.com/beta-terms) say. Please do not post screenshots or write-ups of features we have not announced yet.

## Leave the beta

One click. Open **Settings**, then **Updates**, then **Beta program**, and choose **Leave the beta**. The same button is under **Account** on the website.

When you leave:

- Sysvia stops looking here and goes back to the public releases.
- Your Beta tester badge is removed.
- If this computer is running a beta build, leaving in the app switches it back to the latest public release in one step: Sysvia downloads it and restarts. If you left on the website instead, open **Settings**, then **Updates**, then **Beta program** in the app and choose **Switch to the stable release**. You can also install a public version yourself from the [public releases](https://github.com/DigitxlLink-LLC/sysvia-release/releases/latest). Your computers stay paired and your folders stay as they are.
- You can rejoin whenever you like. We keep the date you first joined.

## New in 2.4.5

<p align="center">
<img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/release-2.4.5-banner.jpg" alt="Sysvia 2.4.5. Mac shortcuts for remote control." width="100%">
</p>

**Better keyboard and mouse controls when you view another computer from a Mac.**

- **Control-click** sends a right-click while you view another computer's screen.
- **Command shortcuts work on a remote Windows or Linux computer.** Use **Command+C** to copy and **Command+V** to paste. Pressing Command by itself still opens the Start menu on Windows.

<img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/release-2.4.5-mac-remote-input.svg" alt="Control-click sends a right-click. Command acts as Control on remote Windows or Linux computers that support the new mapping." width="100%">

Command shortcuts need 2.4.5 on both computers. If the remote session uses the browser video fallback, use **Control** for Windows and Linux shortcuts.

**Try Sysvia free on Windows.** Sign up with your email to try all core features on two computers for seven days. No payment card is required. The trial starts when you sign in on your second computer or when the two computers first connect, whichever comes first. Trial connections are direct. Relay access is included with a license.

<img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/release-2.4.4-windows-trial.svg" alt="The Sysvia trial countdown shows the time remaining in days or hours." width="100%">

[2.4.5 release notes](https://github.com/DigitxlLink-LLC/sysvia-release/releases/tag/v2.4.5) &middot; [All releases](https://github.com/DigitxlLink-LLC/sysvia-release/releases)

## See it in action

The animations from [getsysvia.com](https://getsysvia.com/?utm_source=github&utm_medium=readme&utm_campaign=homepage-showcase), here in the repository. Watch the full walkthrough, or explore the short homepage demos below.

<table>
<tr>
<td width="50%" valign="top">
<h3>The full walkthrough</h3>
<a href="https://github.com/DigitxlLink-LLC/sysvia-release/blob/main/media/showcase/walkthrough.mp4"><img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/showcase/walkthrough-poster.webp" alt="Sysvia walkthrough preview with a Windows desktop, MacBook and work laptop. Select to watch the full video." width="100%"></a>
<p>See file sharing, keyboard and mouse, clipboard, remote screens and extended monitors in the 60-second walkthrough.</p>
<p><a href="https://github.com/DigitxlLink-LLC/sysvia-release/blob/main/media/showcase/walkthrough.mp4">Watch MP4</a> · <a href="https://getsysvia.com/?utm_source=github&utm_medium=readme&utm_campaign=homepage-showcase">Play on website</a></p>
</td>
<td width="50%" valign="top">
<h3>Keyboard &amp; mouse</h3>
<a href="https://github.com/DigitxlLink-LLC/sysvia-release/blob/main/media/showcase/keyboard-mouse.mp4"><img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/showcase/keyboard-mouse.gif" alt="Homepage animation: one pointer crosses two Windows displays and a MacBook, typing with the same keyboard." width="100%"></a>
<p>One keyboard and mouse across independent desktops, with the pointer, magnifier and typing shown together.</p>
<p><a href="https://github.com/DigitxlLink-LLC/sysvia-release/blob/main/media/showcase/keyboard-mouse.mp4">Watch MP4</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>Remote screen</h3>
<a href="https://github.com/DigitxlLink-LLC/sysvia-release/blob/main/media/showcase/remote-screen.mp4"><img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/showcase/remote-screen.gif" alt="Homepage animation: a laptop at a café switches from a Mac screen to a remote Windows desktop and back." width="100%"></a>
<p>Move from a Mac at a café to a Windows PC, then return to the Mac.</p>
<p><a href="https://github.com/DigitxlLink-LLC/sysvia-release/blob/main/media/showcase/remote-screen.mp4">Watch MP4</a></p>
</td>
<td width="50%" valign="top">
<h3>Extended monitors</h3>
<a href="https://github.com/DigitxlLink-LLC/sysvia-release/blob/main/media/showcase/extended-monitors.mp4"><img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/showcase/extended-monitors.gif" alt="Homepage animation: a Mac app window crosses the MacBook, a borrowed PC monitor and a work laptop." width="100%"></a>
<p>Move one app window across the MacBook, a borrowed PC monitor and a work laptop: three viewports into the same desktop.</p>
<p><a href="https://github.com/DigitxlLink-LLC/sysvia-release/blob/main/media/showcase/extended-monitors.mp4">Watch MP4</a> · <a href="https://getsysvia.com/?utm_source=github&utm_medium=readme&utm_campaign=homepage-showcase#features">Try on website</a></p>
</td>
</tr>
</table>

These are scripted website demonstrations with sample computers and screen content, not recordings of live connections or measured transfer performance. The clips use Windows and macOS example screens. [Media sources and reproduction](https://github.com/DigitxlLink-LLC/sysvia-release/blob/main/media/showcase/README.md).

<details>
<summary>More from the walkthrough: files, clipboard and screens</summary>

Five clips from the website walkthrough, with sample computers and files. Connections and transfers are scripted for the demo.

<table>
<tr>
<td width="50%" valign="top">
<h3>File sharing</h3>
<img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/demo-file-sharing.gif" alt="Walkthrough clip: adding a shared folder in Sysvia on a Windows PC. Sample data." width="100%">
<p>Share a folder on your PC and make it available on your Mac.</p>
</td>
<td width="50%" valign="top">
<h3>Clipboard</h3>
<img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/demo-clipboard.gif" alt="Walkthrough clip: a Windows screenshot copied and pasted on a MacBook. Sample data." width="100%">
<p>Copy text, an image or a screenshot, then paste on another computer.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>Keyboard &amp; mouse</h3>
<img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/demo-keyboard-mouse.gif" alt="Walkthrough clip: the pointer moves from a Windows monitor to a MacBook. Sample data." width="100%">
<p>Cross the screen edge and keep typing on the next computer.</p>
</td>
<td width="50%" valign="top">
<h3>Remote screen</h3>
<img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/demo-remote-screen.gif" alt="Walkthrough clip: a Mac displays and controls a Windows PC screen. Sample data." width="100%">
<p>Reach your PC screen from your Mac.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>Extended displays</h3>
<img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/demo-extended-displays.gif" alt="Walkthrough clip: a Mac desktop extends onto a Windows PC monitor. Sample data." width="100%">
<p>Spread your Mac across your PC&rsquo;s monitors.</p>
</td>
<td width="50%" valign="top">
<h3>Watch the whole flow</h3>
<p>See how the five features fit together in the full walkthrough, or explore the interactive homepage cards.</p>
<p><a href="https://github.com/DigitxlLink-LLC/sysvia-release/blob/main/media/showcase/walkthrough.mp4">Watch the full MP4</a> · <a href="https://getsysvia.com/?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=homepage-showcase#features">Try the homepage demos</a></p>
</td>
</tr>
</table>

</details>

## What it does

Sysvia keeps folders in sync between your computers and lets one keyboard and mouse control several of them. Computers connect directly whenever possible, without storing your files in a cloud drive. For computers on different networks, Sysvia can use its relay when a direct connection is unavailable.

| | |
| --- | --- |
| **Folder sync** | Continuous, peer to peer, on Sysvia's own engine. Receive-only folders, a 7-day undo for removed files, interrupted transfers that resume, and renames that move at once. |
| **Workspaces** | Group your computers the way you use them, like a home office or a studio, and choose which of them show notifications. |
| **Input sharing** | One keyboard and mouse across several computers, set up as a desk. Push the pointer off a screen edge and it lands on the next machine. |
| **Remote screen and sound** | See and use another computer's screen from yours, once the person at it allows that. Listen to its sound when separately allowed; a Mac sharing sound needs macOS 13 or later. |
| **Extended monitors** | Use another computer's monitors as extra screens on this one, with no cable. Set a shortcut for each computer and switch between connected desktops without reconnecting. |
| **Clipboard** | Copy text, pictures or screenshots on one computer and paste on another. Files and folders also paste between Windows and Mac, and between Windows computers, when linked on the same network. |
| **Shortcuts and game mode** | Keys that work from anywhere on the computer, and a game mode that stops the keyboard and mouse from leaving it while you play. |
| **Notifications** | Desktop alerts when a computer connects, files arrive, something fails, or an update is ready. |
| **Connect from anywhere** | Let computers on different networks find each other through your account. See [Connect from anywhere](#connect-from-anywhere). |
| **Private by design** | Encrypted connections between your computers, with no cloud file storage. Screen viewing, control and sound sharing each need permission. See [Security](#security). |

## How it works

Install Sysvia on each computer and sign in to the same account. Your computers can find each other on the same network. Computers on another account do not connect.

Choose which folders to share, then set up a desk if you also want one keyboard and mouse across your computers. Folder sync and input sharing can be used independently. Remote screens and extended monitors have their own permission controls.

### Connect from anywhere

To reach computers on different networks, sign in to the same account and open **Settings, General, Connect from anywhere** on both computers. Turn on **Use my Sysvia account to introduce my computers** and keep Sysvia running on both. They try a direct connection first and can use Sysvia's relay when needed. The trial uses direct connections. Relay access requires a license. Relay usage limits depend on your account; see [getsysvia.com](https://getsysvia.com) for current license details.

Keyboard and mouse sharing across screen edges still needs the same local network. For a computer elsewhere, open its remote screen instead.

## Security

Connections between your computers are encrypted. Your files stay on your computers rather than in a cloud drive.

- **Your account sets which computers connect.** Since 2.4.4, both computers must be signed in to the same account. A computer on another account cannot connect, even if it was paired before.
- **You allow screen access.** Choose which computers may view or control a screen. A sharing bar shows when someone is looking or listening.
- **Sound needs its own permission.** Listening starts only after the sharing computer allows it, and the viewer can turn it off with the Sound button.
- **You can take input back.** Press **Ctrl+Alt+Esc** (Mac: **Control+Option+Esc**) to return the keyboard and mouse to this computer.

Found a security problem? Please tell us privately at [support@getsysvia.com](mailto:support@getsysvia.com).

## Screens

The Sysvia interface in Sage, shown with sample computers and files. Select any screenshot to view it at full size.

<table>
<tr>
<td width="50%" valign="top">
<h3>Overview</h3>
<a href="https://github.com/DigitxlLink-LLC/sysvia-release/blob/main/media/screenshots/overview.webp"><img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/screenshots/overview.webp" alt="Sysvia Overview showing shared folders, computers online, transfer activity and recent events." width="100%"></a>
<p>Your computers, folders and recent activity in one place.</p>
</td>
<td width="50%" valign="top">
<h3>Folders</h3>
<a href="https://github.com/DigitxlLink-LLC/sysvia-release/blob/main/media/screenshots/folders.webp"><img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/screenshots/folders.webp" alt="Sysvia Folders showing sync status and details for a selected shared folder." width="100%"></a>
<p>Check sync progress, file counts and the computers sharing each folder.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>Computers</h3>
<a href="https://github.com/DigitxlLink-LLC/sysvia-release/blob/main/media/screenshots/computers.webp"><img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/screenshots/computers.webp" alt="Sysvia Computers showing connected computers and pairing controls." width="100%"></a>
<p>Manage connected computers and open their screens or desks.</p>
</td>
<td width="50%" valign="top">
<h3>Input sharing</h3>
<a href="https://github.com/DigitxlLink-LLC/sysvia-release/blob/main/media/screenshots/input-sharing.webp"><img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/screenshots/input-sharing.webp" alt="Sysvia Input sharing showing host and join controls alongside desk status." width="100%"></a>
<p>Host a desk or join another computer to share your keyboard and mouse.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>Desk layout</h3>
<a href="https://github.com/DigitxlLink-LLC/sysvia-release/blob/main/media/screenshots/desk-layout.webp"><img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/screenshots/desk-layout.webp" alt="Sysvia Desk layout editor showing the local monitor and two connected computers." width="100%"></a>
<p>Arrange computers beside the screen edges where your pointer should cross.</p>
</td>
<td width="50%" valign="top">
<h3>Clipboard settings</h3>
<a href="https://github.com/DigitxlLink-LLC/sysvia-release/blob/main/media/screenshots/clipboard-settings.webp"><img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/screenshots/clipboard-settings.webp" alt="Sysvia Input sharing settings with LAN discovery, clipboard sharing and transport encryption." width="100%"></a>
<p>Control clipboard sharing and automatic discovery from the input settings.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>Remote screen</h3>
<a href="https://github.com/DigitxlLink-LLC/sysvia-release/blob/main/media/screenshots/remote-screen.webp"><img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/screenshots/remote-screen.webp" alt="Sysvia Remote page showing connected computers and screen sharing controls." width="100%"></a>
<p>Open another computer’s screen or choose how to share monitors.</p>
</td>
<td width="50%" valign="top">
<h3>Extended monitors</h3>
<a href="https://github.com/DigitxlLink-LLC/sysvia-release/blob/main/media/screenshots/extended-monitors.webp"><img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/screenshots/extended-monitors.webp" alt="Sysvia Remote advanced view with extended monitor controls for connected computers." width="100%"></a>
<p>Choose a computer to show here or send your desktop to another screen.</p>
</td>
</tr>
</table>

[Screenshot details and capture instructions](https://github.com/DigitxlLink-LLC/sysvia-release/blob/main/media/screenshots/README.md).

## Notifications

Sysvia can tell you about things while it sits in the tray, on Windows and macOS. It watches the sync engine itself, so alerts arrive whether or not the window is open.

| You get a notification when | Example |
| --- | --- |
| A computer connects | **Studio PC connected** |
| A computer has been offline for more than 30 seconds, and again when it is back | **Studio PC went offline**, then **Studio PC is back online** |
| Files arrive from another computer | **cover.psd from Studio PC in Photos**, or **From Studio PC: 3 files updated** |
| A folder has a problem | **Photos needs attention**, or **Photos stopped syncing** |
| An update is available | **Update available**, once for each new version |

Alerts are kept calm on purpose:

- A computer that drops and returns inside 30 seconds is not announced, and connections made during the first 30 seconds after launch are not either.
- Files that arrive close together are grouped into one alert per folder instead of one per file.
- A folder that keeps failing is reported once every few minutes, not on every retry.
- Nothing is shown while the Sysvia window is in front of you. The app already shows it.
- Only the big events play a sound: updates, errors, and a folder finishing a large sync (10 or more files, or a sync that took 20 seconds or longer). Connections and small syncs are silent.
- Notifications cover files that arrive from your other computers, not changes you make on this one.

Clicking an alert brings Sysvia forward and opens the page it was about: Computers for connections, Folders for syncs and problems.

**Settings.** Open the bell at the top of the window, then the settings icon. Under **What should pop up on this computer?** choose **Everything**, **Important only** or **Off**. **More options** has the fine controls: **Desktop notifications** turns every alert off at once; **File syncs**, **Connections**, **Errors and alerts** and **Updates** switch each kind. Your choices are kept even when the window is closed to the tray. **Sound** turns Sysvia's notification sound on or off.

**Which computers show them.** Each workspace has a **Show notifications on** list, and every computer shows notifications until you untick it. Set it in the workspace editor, on the workspace card, or in the bell menu, where one switch per workspace controls this computer. It only holds back connection and file-sync pop-ups: problems, updates and security alerts always show, and a muted computer still lists everything in the bell menu. The choice follows your account. **Quiet hours** holds desktop alerts between two times you choose, across midnight if needed; the bell list still records them. **Send a test notification** shows a real alert and tells you why one did not appear: switched off, held by quiet hours, refused by the system, or hidden by Focus assist or Do Not Disturb.

**macOS.** Allow notifications for Sysvia the first time macOS asks, or later under System Settings, Notifications, Sysvia. Focus modes and Do Not Disturb hide them, as with any app.

**Windows.** Alerts come from the installed app and follow Focus assist. If you do not see them, check Settings, System, Notifications.

## Set up a desk

Install and open Sysvia on each computer, and sign in to the same account on each. Then:

1. On the computer whose keyboard you want to use, open **Input sharing** and choose **Host this desk**.
2. On the other computer, choose **Join** and enter the host's LAN address. Input sharing can copy it for you.
3. Wait for that computer to appear under **Active sessions**. "Nearby" only means a discovery packet arrived.
4. Open the layout, snap the other computer to the edge it physically sits on, and apply.
5. Push the pointer off that edge.

> [!NOTE]
> Both computers must be open and on the same subnet. A desktop on Ethernet and a laptop on a different Wi-Fi range will not see each other.

Keyboard sharing is optional, and leaving it off does not stop folder sync. For folders and remote screens across different networks, see [Connect from anywhere](#connect-from-anywhere).

## Shortcuts and game mode

These work from anywhere on the computer, even while a game or another app is in front.

| Shortcut | What it does |
| --- | --- |
| `Ctrl+Alt+Esc` | Take the pointer back if it sticks on the other computer. On a Mac: `Control+Option+Esc`. Built in, so it always works, and it cannot be changed. |
| `Ctrl+Alt+G` | Turn game mode on or off. On a Mac: `Control+Option+G`. |
| `Ctrl+Alt+2` | Show the other computer's primary display on this monitor. Press it again or `Esc` to close. On a Mac: `Control+Option+2`. |
| `Ctrl+Alt+D` | Open remote screen to another of your computers. On a Mac: `Control+Option+D`. |
| `Ctrl+Alt+1` | While another computer's monitors are added to yours, flip the keyboard and mouse between this computer and that one. On a Mac: `Control+Option+1`. |
| `Ctrl+Alt+3` | Switch lent monitors between this computer and the other computer’s desktop. |
| `Ctrl+Alt+E` | Send this computer's desktop to connected computers. Each receiving computer asks first unless you allowed it without asking. |
| `Ctrl+Alt+S` | Bring the Sysvia window to the front. |
| Your choice | **Show [computer] on these monitors**, one shortcut for each other computer. The first press connects, another computer's shortcut switches to it, and pressing the current computer's shortcut returns to this desktop. |

Everything except `Ctrl+Alt+Esc` can be changed under **Settings, Shortcuts**.

**Game mode** is for the computer that is sharing its keyboard and mouse (the host). While it is on, the pointer no longer crosses to another computer and your input stays on this one. Turn it on from the **Input sharing** page or with `Ctrl+Alt+G`. It always starts off when Sysvia launches and turns itself off if you stop hosting. On Windows it also holds the cursor on the monitor your game is on. Taking the keyboard back with `Ctrl+Alt+Esc` releases it.

**Shortcut confirmation.** An icon, the Sysvia name and a clear status appear briefly over your apps. Turn confirmations off under **Settings, Shortcuts**.

<img src="https://raw.githubusercontent.com/DigitxlLink-LLC/sysvia-release/main/media/release-2.3.6-shortcut-confirmation.svg?rev=64edac5" alt="The Game mode status card with its icon, Sysvia name and on/off messages" width="100%">

<details>
<summary id="macos-permissions">macOS permissions</summary>

<br>

- **Local Network** must be allowed so Sysvia can find your other computers.
- **Accessibility** must be on for Sysvia and for `sysviad`. Restart after granting it.
- **Screen Recording** must be on for `sysviad` on any Mac whose screen you view from another computer.
- For remote screen macOS also asks about **Screen Recording** and **Accessibility** the first time someone looks at, or controls, this Mac. Allow the entries named Sysvia. Only the person at the Mac can do this.
- Sharing a Mac's sound needs **macOS 13 or later** and **Screen Recording** permission, plus permission for the listening computer in Sysvia.
- **Notifications** should be allowed if you want [desktop alerts](#notifications).

</details>

## Current limits

- Using a Mac as an extra monitor for a Windows PC is a preview: the picture can be much less smooth than the other direction.
- There is no Linux beta yet.
- Beta builds can break sync between a beta computer and a computer on an older version.
- Betas carry no support commitment and no warranty.
- For a folder that already exists, ignore patterns and versioning are not editable yet.
- Folder sync needs both computers connected, either directly or through Sysvia's relay. Relay usage is subject to your account's allowance.
- The clipboard carries text and images (up to 10 MB each). Files and folders can be pasted between Windows and Mac, and between Windows computers, on the same network, signed in to the same account with both computers on 2.4.4 or later. Keep the source computer connected until the paste finishes. A Mac accepts up to 16 GB at a time. Linux file copy and paste and dragging files between computers are not supported yet; use folder sync instead.
- Keyboard and mouse do not cross subnets, a VPN or the internet.
- Remote screen and extended monitors need the computers to connect on one network or with [Connect from anywhere](#connect-from-anywhere) on both. The connection and any relay allowance affect the available quality and speed.
- A Windows PC can lend its monitors only after the virtual display driver is installed (Windows 11, 64-bit).
- Game mode keeps the cursor on one monitor on Windows only. On a Mac it only stops the pointer crossing to another computer.

## Community and support

**[Join the Sysvia Discord](https://discord.gg/CjT8cNeh5h)** to ask questions, report problems, suggest features and share your setup. Release announcements are posted there too.

For a beta build, see [Report a problem](#report-a-problem). When reporting a problem, include your Sysvia version, the operating systems on both computers, what you expected and what happened. You can find the app version under **Settings, Updates**.

For private support or security reports, email [support@getsysvia.com](mailto:support@getsysvia.com).

## Reference

<details>
<summary>Network ports</summary>

<br>

| Port | Used for | Notes |
| --- | --- | --- |
| 22000 | Folder data | |
| 21037 UDP | Folder discovery on the LAN | |
| 8384 | Folder sync local API | `127.0.0.1` only. Do not publish it. |
| 24810 | Desk session | |
| 24811 | Window control | `127.0.0.1` only. |
| 24812 UDP | Desk discovery | |
| 24813 | Screen frames for the viewer | `127.0.0.1` only. |
| 5353 UDP | mDNS, `_sysvia._tcp` | |

</details>

<details>
<summary>Files on disk</summary>

<br>

Desk config, peers, role and layout live in `config.json`:

| OS | Location |
| --- | --- |
| Windows | `%APPDATA%\sysvia\config.json` |
| macOS | `~/Library/Application Support/sysvia/config.json` |
| Linux | `~/.config/sysvia/config.json` |

Stop Sysvia before editing it. The daemon rewrites the file.

Folder sync keeps its own keys, settings and index in a `sync-engine` folder in the same place. Deleting it creates a new Device ID, and other computers have to be paired again. Accounts after the first keep theirs under `sync-engine-accounts`.

Files that sync removes are kept in a `.sysvia/trash` folder inside each synced folder. That folder is never synced.

Notification choices are kept in `notification-preferences.json`, and shortcut choices in `shortcut-preferences.json`, in the app's data folder.

</details>

<details>
<summary>Open-source components</summary>

<br>

The folder sync engine and the desk daemon are MIT. Interface icons are [Lucide](https://lucide.dev), ISC.

</details>

<details>
<summary>For the team: publishing a beta</summary>

<br>

Betas are built on the maintainers' machines and uploaded here with the release script, which reads this repository from `release-feed.json`:

```sh
npm run release -- --channel beta --version 3.0.0-beta.1 --notes "What changed and what to test."
```

- Give a beta a prerelease version (`x.y.z-beta.n`). Public releases go to [sysvia-release](https://github.com/DigitxlLink-LLC/sysvia-release) as usual. Then upload the same build here too, so testers always have something at least as new as the public release:

  ```sh
  npm run release -- --skip-build --target beta
  ```
- Releases here are normal releases, not GitHub pre-releases, so the updater finds them as the latest release.
- Testers are updated from this repository only while their account is in the beta program. The repository is public, so the installers are not secret. Joining is what makes the app look here.

</details>
