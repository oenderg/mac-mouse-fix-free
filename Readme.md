<h1><img src="tools/assets/icon-free.png" width="72" align="absmiddle">&nbsp;mac-mouse-fix-free</h1>

**[Mac Mouse Fix](https://github.com/noah-nuebling/mac-mouse-fix) with the 30-day trial removed.** An unofficial macOS build of the mouse driver, rebuilt automatically from every upstream release, signed, with working auto-updates.

> Not affiliated with or endorsed by Noah Nuebling. If Mac Mouse Fix is useful to you, he sells it for a few bucks at [macmousefix.com](https://macmousefix.com/), and that is what pays for the project.

## Install

Requires macOS 11 or newer. Universal binary, Apple Silicon and Intel.

```bash
curl -fsSL https://raw.githubusercontent.com/oenderg/mac-mouse-fix-free/main/tools/install.sh | bash
```

It downloads the [latest release](https://github.com/oenderg/mac-mouse-fix-free/releases/latest), verifies the signature, backs up whatever Mac Mouse Fix you already have into `~/Library/Application Support/MacMouseFix-backups/`, installs, and launches. No `sudo`, and it doesn't want your password. If a `curl | bash` one-liner ever asks for one, that's your cue to read it first: [this one is short](tools/install.sh).

Then grant **Accessibility** in System Settings → Privacy & Security, which the app needs to remap your mouse. The installer opens the right pane for you. Your existing settings carry over (same bundle ID).

<details>
<summary><b>Manual install</b>, if you'd rather not pipe a script into bash</summary>

```bash
# download MacMouseFixApp-<version>-unlocked.zip from the releases page and unzip it, then:
osascript -e 'quit app "Mac Mouse Fix"'
ditto "/Applications/Mac Mouse Fix.app" ~/Desktop/MacMouseFix-backup.app   # if you have one already
rm -rf "/Applications/Mac Mouse Fix.app"
ditto "/path/to/unzipped/Mac Mouse Fix.app" "/Applications/Mac Mouse Fix.app"
xattr -dr com.apple.quarantine "/Applications/Mac Mouse Fix.app"
tccutil reset Accessibility com.nuebling.mac-mouse-fix.helper
open "/Applications/Mac Mouse Fix.app"
```

The `xattr` line matters when you download through a browser: browsers tag downloads with `com.apple.quarantine`, and these builds aren't notarized, so Gatekeeper blocks the first launch. The installer script sidesteps this by downloading with `curl`. The `tccutil` line clears the permission entry belonging to your previous copy, because macOS binds a grant to the bundle ID *and* the code signature.

</details>

<details>
<summary><b>What's different from upstream</b></summary>

| | Upstream 3.x | mac-mouse-fix-free |
|---|---|---|
| After 30 days | asks for a license key, the helper stops until you buy | fully licensed, no key, no countdown |
| About tab | trial counter, then a thank-you | "This is an unlocked build" |
| License key | used | not needed (and not read: see below) |
| Auto-update | upstream's feed | this repo's feed, signed with this repo's key |
| Everything else | | upstream's code, unmodified |

The unlock is upstream's own `FORCE_LICENSED` compilation flag, defined on the app and the helper. With it, `GetLicenseState.get()` returns a licensed state through `licenseStateFromOverrides()`, so nothing counts the trial down and the helper never locks itself. There are no fake responses to Gumroad and no network call is needed to stay licensed.

Two smaller changes come with it: the `keychain-access-groups` entitlement is dropped (the one entitlement that needs a provisioning profile, which a self-signed build doesn't have), and Sparkle is pointed at this repo. Dropping the keychain group means the app keeps its own keychain item: a license key from a previous, official copy is not read — which is fine, because it is not needed. The "Buy Mac Mouse Fix" button and the license window are still upstream's and still work.

</details>

<details>
<summary><b>How it works</b></summary>

The patch is a script, not a fork's worth of diverging commits. [`tools/unlock_pro.py`](tools/unlock_pro.py) runs against a pristine upstream release tag and does four things:

1. Defines `FORCE_LICENSED` on the app and helper targets in the Xcode project.
2. Drops the `keychain-access-groups` entitlement from the app and the helper.
3. Repoints Sparkle's feed (in `Shared/Constants.h`, which sets it at runtime, and in `Info.plist`) and its EdDSA public key at this repo.
4. Rewords the two UI strings that literally say "FORCE_LICENSED".

Every edit is anchored on a build setting, declaration or literal string rather than a line number, and a missing anchor is a hard failure: a red build beats a silently locked one.

Branches:

- **`tooling`** is the source of truth: the README source, the workflows, `tools/`.
- **`main`** is rebuilt as *upstream `master` + one commit of tooling*, so GitHub's comparison view reads "1 commit ahead". It is force-pushed; never edit it directly.
- **`unlocked`** is the pristine upstream release tag with the patch applied, regenerated on each new release. This is the exact source every release binary is built from.

A workflow checks for a new upstream release every hour, and a daily run backs it up. When there is one it regenerates `unlocked`, builds on a macOS runner, signs, publishes a release and updates the appcast. If a release can't be built, nothing is published and the previous release stays in place. A release whose tag doesn't carry that version's source (upstream sometimes publishes a binary-only release) is skipped until it does.

</details>

<details>
<summary><b>Signing</b></summary>

Builds are signed with a self-signed certificate and not notarized. The designated requirement is `identifier "com.nuebling.mac-mouse-fix" and certificate root = H"…"`, which doesn't change from build to build, so the Accessibility grant survives updates. Check yours:

```bash
codesign -d -r- "/Applications/Mac Mouse Fix.app"
```

</details>

<details>
<summary><b>Build it yourself</b></summary>

```bash
git clone --depth 1 --branch 3.1.0 https://github.com/noah-nuebling/mac-mouse-fix.git src
git clone --branch tooling https://github.com/oenderg/mac-mouse-fix-free.git ci
python3 ci/tools/unlock_pro.py src
bash ci/tools/build.sh src 3.1.0 "$PWD/dist"
```

You'll need Xcode. Without `SIGN_IDENTITY` set the app is ad-hoc signed, which works but loses its permission grants on every rebuild. The upstream project is built as its `App` scheme; no SwiftPM packages are fetched, everything is vendored.

</details>

<details>
<summary><b>Licence</b></summary>

Mac Mouse Fix is licensed under the [MMF License](https://github.com/noah-nuebling/mac-mouse-fix/blob/master/License), which is not a standard open-source licence. In short, it lets you publish a modified copy for free, and asks two things: that it's apparent the work is derived from Mac Mouse Fix, and — unless your source is a substantial, separate derivative work — that the monetization systems (licensing, trial, payment) be left in place and working.

This fork keeps all of that code but switches the trial off with upstream's own build flag, so it leans on the "substantial derivative work" reading for altering the monetization. Reasonable people could read it differently; the honest summary is that it is a **free, unofficial, derived build**, and upstream's purchase page is one click away in the app. If the author objects, this repo's `tooling` branch is the only copy, and this README is where to say so.

</details>

---

> ### Below is upstream's README, unmodified
>
> Install with the command above, not the download button or `brew`: those give the **official, locked** build. Pricing and the "free for 30 days" terms don't apply to this build.

---
<!--
THIS FILE IS AUTOMATICALLY GENERATED - EDITS WILL BE OVERRIDDEN
-->
<details>
<summary>󠁧󠁿🇬🇧 English</summary>

  **🇬🇧 English**\
  [🇩🇪 Deutsch](Markdown/LocalizedDocuments/de/Readme.md)\
  [🇪🇸 Español](Markdown/LocalizedDocuments/es/Readme.md)\
  [🇮🇹 Italiano](Markdown/LocalizedDocuments/it/Readme.md)\
  [🇳🇴 Norsk bokmål](Markdown/LocalizedDocuments/nb/Readme.md)\
  [🇧🇷 Português (Brasil)](Markdown/LocalizedDocuments/pt-BR/Readme.md)\
  [🇹🇷 Türkçe](Markdown/LocalizedDocuments/tr/Readme.md)\
  [🇨🇿 Čeština](Markdown/LocalizedDocuments/cs/Readme.md)\
  [🇷🇺 Русский](Markdown/LocalizedDocuments/ru/Readme.md)\
  [🇺🇦 Українська](Markdown/LocalizedDocuments/uk/Readme.md)\
  [🇸🇦 العربية](Markdown/LocalizedDocuments/ar/Readme.md)\
  [🇨🇳 中文 (简体)](Markdown/LocalizedDocuments/zh-Hans/Readme.md)\
  [🇯🇵 日本語](Markdown/LocalizedDocuments/ja/Readme.md)\
  [🌎 Help translate!](https://redirect.macmousefix.com/?locale=en&target=mmf-localization-contribution)
</details>

  

  

  

  

  

<br>

<div align="center">
    <a href="https://macmousefix.com/">
        <img src="Markdown/Media/AppIconRound3.png" width="200" height="auto">
    </a>
    <h1>Mac Mouse Fix</h1>  
    <p>Make Your $10 Mouse Better Than an Apple Trackpad!</p>
</div>

<br>
<br>

<div align="center">
    <table>
        <th><a href=https://macmousefix.com/>Website&nbsp;↗</a></th>
        <td><a href=https://redirect.macmousefix.com/?locale=en&target=mmf-help-and-feedback>Help&nbsp;&amp;&nbsp;Feedback</a></td> 
        <td><a href=https://redirect.macmousefix.com/?locale=en&target=mmf-releases>Releases</a></td> 
        <td><a href="Acknowledgements.md">Acknowledgements</a></td>
    </table>
    <img src="https://img.shields.io/github/downloads/noah-nuebling/mac-mouse-fix/total?color=25c65f&label=Downloads">
</div>

<br>
<br>
<br>
<br>
  
  

  

Mac Mouse Fix is an app that makes your mouse better.

I want to turn Mac Mouse Fix into the best mouse driver *of all time*! Some features are still missing at the moment, but I think it already **turns regular mice into the best input devices for Macs** in some ways. At the same level or even better than an Apple Trackpad or a Logitech MX Master mouse.

For more information on how exactly Mac Mouse Fix enhances your mouse, visit the [website](https://macmousefix.com/).

  



<a name="features"></a> 
## Features

See the [website](https://macmousefix.com/#trackpad) for an overview of the features of Mac Mouse Fix, including video demos!

For more details, see the [Releases](https://github.com/noah-nuebling/mac-mouse-fix/releases).

  

<a name="installation"></a>
## Installation

Download the latest version of Mac Mouse Fix on the [website](https://macmousefix.com/).

You can also install Mac Mouse Fix through [Homebrew](https://brew.sh/)! Just type the following command into the terminal:

```bash
brew install mac-mouse-fix
```

You can download older versions of Mac Mouse Fix under [Releases](https://github.com/noah-nuebling/mac-mouse-fix/releases).

<a name="macos-compatibility"></a>
## macOS compatibility

The latest version of Mac Mouse Fix is made for **macOS 11 Big Sur** or later.
  
If you're on macOS **10.11 El Capitan** or later, you can use the [latest version of Mac Mouse Fix 2](https://redirect.macmousefix.com/?locale=en&target=mmf2-latest). Mac Mouse Fix 3.0.0 and later might still work on your machine, but they will have visual issues and some features might not work properly.



<a name="pricing"></a> 
## Pricing

See the [website](https://macmousefix.com/#price) for an overview of the pricing for Mac Mouse Fix 3.<br>
Mac Mouse Fix 2 and below will remain free forever.

<a name="uninstallation"></a> 
## Uninstallation

Uninstall Mac Mouse Fix by simply moving it to the bin. 

However, there will be files left on your system. To get rid of these files I recommend the awesome [AppCleaner by FreeMacSoft](https://freemacsoft.net/appcleaner/).

Under macOS, it is not feasible for apps to delete these leftover files by themselves when you delete the app. That's why I highly recommend using an app like AppCleaner.

<a name="what-people-say"></a> 
## What people say

Thanks so much to everyone sharing their excitement about Mac Mouse Fix!<br>
On the [website](https://macmousefix.com/) you can find a collection of nice things people have said about the app.

  

<a name="tips"></a> 
## Tips

- **Manage windows with a simple Click and Drag**

  [Swish](https://highlyopinionated.co/swish/) is my favorite way to manage windows on macOS. With a simple swipe on your trackpad, it lets you position any window so it takes up half, a quarter, or the whole screen.
  
  Swish is designed for trackpad gestures, but with Mac Mouse Fix you can use it from any third-party mouse! Just go to Mac Mouse Fix and set any button's 'Click and Drag' action to 'Scroll & Navigate' and then you can snap windows with a simple Click and Drag.
  
  Anything you can do with a two-finger swipe on an Apple trackpad works just as well with the 'Scroll & Navigate' feature in Mac Mouse Fix.

- **Control Screen Brightness, Audio Volume, or Media Playback right from your mouse**

  Mac Mouse Fix lets you use **any key on your keyboard** directly from your mouse -
  even special keys only found on Apple keyboards that let you control Screen Brightness, Audio Volume, Media Playback, and more.
  
  If you don't have an Apple keyboard at hand, **hold Option (⌥)** to choose the special Apple keys.

  <img src="Markdown/Media/Apple-Keys-Demo.gif" width="700">

<a name="questions"></a> 
## Questions

- **Is Mac Mouse Fix native on Apple Silicon?**
    
  Yes, Mac Mouse Fix runs 100% native on Apple Silicon.

- **Why is there a delay when I click?**

  When you click, Mac Mouse Fix might wait to see if you're going to double click.<br>
  To remove the delay for a button, delete any 'Double Click' actions for that button.


- **Can I open App Exposé through a Click and Drag Gesture?** 

  Yes! Just choose the 'Spaces & Mission Control' Action and then Click and Drag *down*.
  
  If this doesn't work, it's likely because the 'App Exposé' trackpad gesture is disabled on your Mac.<br>
  You can enable the gesture under System Settings or by running the following command in the terminal:
  
  ```bash
  defaults write com.apple.Dock showAppExposeGestureEnabled -bool TRUE; killall Dock
  ```
  
    

- **Are there 'App-Specific Settings' or 'Profiles'?**
  
  In Mac Mouse Fix 2, you can **disable features like Smooth Scrolling** under `More... > App-specific settings`.
  
  In Mac Mouse Fix 3, this feature doesn't exist yet. <br>
  Both 'app-specific settings' and 'mouse-specific settings' are planned, but I don't have a timeline yet for when they'll be released.
  
  **Tip:** Until 'app-specific settings' arrive in Mac Mouse Fix 3, you can do this:
  - Open the `General` tab
  - Turn on `Show in Menu Bar`
  - Now you can **disable features like Smooth Scrolling** directly from the Menu Bar
  
  I'm also interested to hear what your *use case* is. Feel free to submit a [feature request](https://redirect.macmousefix.com/?locale=en&target=mmf-feedback-feature-request). Your input will help make the feature as good as possible once it arrives.
  
  

- **Is my mouse supported?**

  Probably. If you want to know for sure, it's best to download Mac Mouse Fix and try it out.
  
  Mac Mouse Fix works very well with most mice. However, on certain mice designed to be used with proprietary driver software like Logitech Options, Mac Mouse Fix can't recognize all the buttons at the moment. 
  
  That's because these mice communicate with your computer using a special, proprietary protocol, instead of the standard USB protocol.<br>
  I would love to add full compatibility for these mice at some point, but it's a ton of work and it won't be coming soon.

- **Some buttons on my mouse are not recognized**

  See the question **'Is my mouse supported?'** above.

- **Is the Magic Mouse supported?**

  I might add features in the future which enhance the Apple Magic Mouse, but currently, Mac Mouse Fix has no effect on it.
  
    


    

- **Are tiltable scroll wheels supported?**

  Some mice let you tilt the scroll wheel left or right to scroll horizontally. Mac Mouse Fix will make this feel more natural and easy to control. However, it's not currently possible to trigger other actions, such as switching between desktops, by tilting the scroll wheel. I'd love to implement this feature at some point, but it's a ton of work and it won't be coming soon.
  
    

- **Turning off pointer acceleration**

  Mac Mouse Fix doesn't let you turn off the pointer acceleration, but if you're on **macOS 14 Sonoma** or later, you can turn off the pointer acceleration under `System Settings > Mouse > Advanced... > Pointer acceleration`.
  
  I plan to add really nice ways to improve pointer acceleration in the future, but I'm not sure when that's coming.

- **What's the difference between Mac Mouse Fix 2 and 3?**
  
  **Monetization:** <br>
  Mac Mouse Fix 2 is 100% free, and I plan to keep supporting it. <br>
  Mac Mouse Fix 3 is free for 30 days, then costs a few bucks to own. 
  
  **Features:** <br>
  Here's a [feature comparison](https://redirect.macmousefix.com/?locale=en&target=mmf-version-2-vs-3). I wrote it shortly after Mac Mouse Fix 3 released – so it may be slightly out of date. <br>
  You can also download Mac Mouse Fix [2](https://redirect.macmousefix.com/?locale=en&target=mmf2-latest) and [3](https://macmousefix.com/) for free to evaluate them yourself!

- **Does Mac Mouse Fix collect my data?**

  Mac Mouse Fix does not have ads, and it does not collect any personal information about you.
  
  However, at the moment that you buy the app, the sales provider Gumroad.com collects some personal info, such as your email address, and this info is visible to me. This is necessary to be able to issue refunds, send a license key to your email, etc. I cannot turn this off. To learn more about the data collected when you buy Mac Mouse Fix, see the [Gumroad Privacy Policy](https://gumroad.com/privacy).

- **How many devices can I use my license on?**
  
  Your license works on **all your Macs**. <br>
  The goal is that you can just buy a license, activate it, and never have to worry about it again. <br>
  If you log in with the same Apple Account, the license will even sync automatically to your other devices via iCloud!
  
  If you encounter problems activating your license, you can [send me an email](https://redirect.macmousefix.com/?locale=en&target=mailto-noah). <br>
  I sometimes take a while to answer. I'm sorry about this. But I will get back to you!
  
  There is one restriction: <br>
  Licenses are not meant to be shared publicly. One license is meant for one person. Publicly shared licenses might be invalidated. (Sharing with your mom is ok.)

  
  

- **Will my license work with future versions?**
   
  Your license covers all Mac Mouse Fix 3.x versions.
  
  Future versions, like 4.0, may require a new purchase, but I'll try to avoid this, unless it's necessary to support the continued development of the app.

- **Is there a refund policy?**

  There is no official refund policy, but the app is free for 30 days.
  
  If you experience any problems after buying the app, just reach out to me, and I will do my best to help.

- **Will Mac Mouse Fix still be Open Source now that it's monetized?**

  Yes, Mac Mouse Fix will still be open source!
  
  I encourage anyone to use the source code of Mac Mouse Fix in their own projects, as long as they don't release a simple copy of Mac Mouse Fix.
  
  Learn about the details in the [MMF License](https://github.com/noah-nuebling/mac-mouse-fix/blob/master/License) which Mac Mouse Fix 3 and later are licensed under.

    

- **Can I get Mac Mouse Fix for free if I already donated?**

  Yes! If you donated via PayPal, click [here](https://redirect.macmousefix.com/?locale=en&target=mmf-apply-for-milkshake-license) to receive a **free license**.









<a name="how-you-can-contribute"></a> 
## How you can contribute

There are several ways to help the project.<br>
Check out the [Acknowledgements](Acknowledgements.md) for more info on who has already contributed!

  

- **Giving feedback**
    
  You can help by sharing your **ideas**, **issues** and **feedback** via the [Feedback Assistant](https://noah-nuebling.github.io/mac-mouse-fix-feedback-assistant/?type=bug-report).

- **Contributing money**
  
  I hope to be able to sustain myself financially through Mac Mouse Fix. That way, I can keep improving and working on the app. If you would like to help, you can:
  1. Buy Mac Mouse Fix by clicking the button in the app, or clicking [here](https://noahnuebling.gumroad.com/l/mmfinappusd).
  2. [Tip me](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=ARSTVR6KFB524&source=url&lc=en_US) on PayPal. I don't get a lot of money from this, but it's always cute and motivating to get a donation.
  3. [Sponsor me](https://github.com/sponsors/noah-nuebling) on GitHub. A monthly sponsorship is a great way to support the project and help me have a more stable income.

- **Adding translations**
  
  Mac Mouse Fix is available in English, German as well as the languages listed in the [Acknowledgements](Acknowledgements.md).
  
  If you would like to **help translate the project**, see the [Translation Guide](https://redirect.macmousefix.com/?target=mmf-localization-contribution).<br>
  If you want to **report missing or suboptimal translations**, that's also very helpful. The best way to report problems is by commenting under the [Translation Guide](https://redirect.macmousefix.com/?target=mmf-localization-contribution).

- **Contributing code**

    

  If you would like to contribute code, that's awesome! I'll be happy about any [pull requests](https://github.com/noah-nuebling/mac-mouse-fix/pulls).
  
  However, I might not accept all pull requests. If you want to make sure that your work is not wasted, you can submit an initial pull request that only *describes* the changes you want to make, but contains little or no code. Then I can give you feedback and tell you if I would adopt the changes you want to make in that way.

**Thank you** to everyone who has already contributed and supported me in trying to make the best mouse driver *of all time*! :)🚀
