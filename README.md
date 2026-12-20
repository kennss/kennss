### Hi, I'm Kennt

[![Website](https://img.shields.io/badge/Website-www.calidalab.ai-f5b301?style=for-the-badge&labelColor=0A0A0A&logo=safari&logoColor=f5b301)](https://www.calidalab.ai)

---

<a href="https://www.calidalab.ai/spectashell/">
  <img src="./assets/spectashell-card.svg" alt="SpectaShell, free beta for Mac, iPad and iPhone: walk away, it keeps watching. Three devices on the same pane, plain SSH on port 22, no account, keys behind Face ID" width="100%"/>
</a>

**The terminal for AI agents and the SSH client, in one app — Mac, iPad, iPhone.**
Your shells keep running on their machine. When an agent needs you, your lock screen says so.

<p align="center">
  <img src="./assets/spectashell-mac.jpg" alt="SpectaShell on the Mac: Claude Code, Codex and a dev server side by side" height="210"/>
  <img src="./assets/spectashell-ipad.jpg" alt="SpectaShell on the iPad: a training run followed live" height="210"/>
  <img src="./assets/spectashell-iphone.jpg" alt="SpectaShell on the iPhone: answering Claude Code's permission prompt" height="210"/>
  <br/><sub><b>Mac</b> — agents side by side &nbsp;·&nbsp; <b>iPad</b> — follow the run &nbsp;·&nbsp; <b>iPhone</b> — answer the prompt</sub>
</p>

- **Claude asks, you answer from the couch** — lock screen → the very pane that's asking → done.
- **Never drops** — Wi-Fi, sleep, quitting the app: the shell keeps running.
- **Pick up anywhere** — start on the Mac, carry on from the iPad or iPhone. Same pane, same scrollback.
- **Plain SSH, no account** — port 22, no root, keys in the Secure Enclave. The keeper is [open source](https://github.com/kennss/spectashell-keeper).
- **Also a full SSH client** — two-pane SFTP, port forwarding, jump hosts, snippets and triggers; imports `~/.ssh/config`, DigitalOcean and AWS.

<p align="center">
  <a href="https://www.calidalab.ai/spectashell/download/SpectaShell.dmg"><img src="https://img.shields.io/badge/Mac_Beta-Download-f5b301?style=for-the-badge&logo=apple&logoColor=f5b301&labelColor=0A0A0A" alt="Download the Mac beta"/></a>
  <a href="https://testflight.apple.com/join/wMgwwcKb"><img src="https://img.shields.io/badge/iPad_%26_iPhone-TestFlight-f5b301?style=for-the-badge&logo=appstore&logoColor=f5b301&labelColor=0A0A0A" alt="Join the iPad and iPhone beta on TestFlight"/></a>
  <br/><sub>Free beta · macOS 15, iPadOS 18, iOS 18 or later</sub>
</p>

---

> ### New here? Start with **[SiliconScope](https://siliconscope.calidalab.ai)** — free &amp; sudoless.
> [![stars](https://img.shields.io/github/stars/kennss/SiliconScope?style=flat&logo=github&label=stars&color=f5b301&labelColor=0A0A0A)](https://github.com/kennss/SiliconScope) &nbsp; [![downloads](https://img.shields.io/github/downloads/kennss/SiliconScope/total?style=flat&logo=github&label=downloads&color=f5b301&labelColor=0A0A0A)](https://github.com/kennss/SiliconScope/releases) &nbsp;·&nbsp; localized in **6 languages** &nbsp;·&nbsp; featured by *OWC Rocket Yard* (US) · *applech2* (JP) · *ifun.de* (DE) · *MacMagazine* (BR) · *GitHubDaily* (CN)

Architect and builder of **privacy-first, on-device software** — Apple-Silicon-native tools,
end-to-end-encrypted messaging, and document tooling. Founder of **[Calida Lab](https://calidalab.ai)**.

I build software that runs on *your* device, under *your* control — local-first, sudoless,
and honest about what it can (and can't) measure.

#### Building

**Apple Silicon & on-device**
- **[SiliconScope](https://github.com/kennss/SiliconScope)** — a sudoless Apple-Silicon system
  monitor (native SwiftUI) with first-class **ANE / Media Engine / memory-bandwidth** tracking
  and a local-LLM "AI Workload" cockpit. Signed & notarized. · [site](https://siliconscope.calidalab.ai)
  <br />[![stars](https://img.shields.io/github/stars/kennss/SiliconScope?style=flat&logo=github&label=stars&color=f5b301&labelColor=0A0A0A)](https://github.com/kennss/SiliconScope) [![downloads](https://img.shields.io/github/downloads/kennss/SiliconScope/total?style=flat&logo=github&label=downloads&color=f5b301&labelColor=0A0A0A)](https://github.com/kennss/SiliconScope/releases)
- **[SpectaShell](https://www.calidalab.ai/spectashell/)** — the terminal for AI agents, above ↑ ·
  [spectashell-keeper](https://github.com/kennss/spectashell-keeper)
- **[SpectArk](https://github.com/kennss/SpectArk)** — versioned incremental backup for macOS:
  back up only what's *precious* (your source), not the whole system. APFS snapshots, in-app
  restore, scheduled/realtime, NAS.
- **[Spectalo](https://spectalo.calidalab.ai)** — on-device AI video player: Whisper subtitles
  + translation, entirely on your Mac/iPad.
- **[SpectaLing](https://spectaling.calidalab.ai)** — on-device transcription + live translation
  for Mac/iPad — a privacy-first MacWhisper alternative.
- **[HWPad](https://github.com/kennss/hwpad)** — iPad HWP/HWPX viewer + Apple Pencil annotation,
  on the rhwp engine. [Free on the App Store](https://apps.apple.com/app/id6773033442).

**Privacy & sovereign systems**
- **[SnowChat](https://github.com/kennss/SnowChat-Client)** — an end-to-end encrypted messenger that needs no
  phone number or email and can run on your own server: Signal-protocol chats, encrypted groups and
  voice calls. *(+ **SnowClaw**,
  an E2EE on-device AI agent.)*
- **[dart-signal-protocol](https://github.com/kennss/dart-signal-protocol)** — a pure-Dart
  implementation of the Signal Protocol, with zero native dependencies.

**Fixing what SnowChat stands on**

SnowChat's end-to-end encryption and its calls are built on open-source libraries.
When I found a defect in one, I fixed it upstream rather than patching around it.

- **[pinenacl-dart](https://github.com/ilap/pinenacl-dart)** (pure-Dart NaCl) — found and fixed a
  long-standing bug in `crypto_sign`: `_modL` overflowed its `Int32List` for large secret scalars and
  produced Ed25519 signatures that failed verification
  ([#24](https://github.com/ilap/pinenacl-dart/issues/24),
  [#25](https://github.com/ilap/pinenacl-dart/pull/25)). A follow-up removed secret-dependent
  division and boxing from the limb carries and the Salsa20 state
  ([#26](https://github.com/ilap/pinenacl-dart/pull/26)). Both merged; #25 came with regression tests
  that fail before the fix.
- **[flutter_callkit_incoming](https://github.com/hiennguyen92/flutter_callkit_incoming)** —
  implemented Android's self-managed Telecom `ConnectionService`, which until then was an 8-line stub,
  so incoming calls go through the system telephony path instead of a plain full-screen Activity
  ([#809](https://github.com/hiennguyen92/flutter_callkit_incoming/pull/809), merged).

#### Focus

On-device AI · Apple Silicon · end-to-end encryption · document tooling · local-first, sovereign systems.

#### Activity

<div align="center">
  <img height="160" alt="GitHub stats" src="https://github-readme-stats-three-gamma-58.vercel.app/api?username=kennss&show_icons=true&include_all_commits=true&hide_border=true&bg_color=0A0A0A&title_color=F5B301&icon_color=F5B301&text_color=ECECEC&rank_icon=github" />
  <img height="160" alt="Top languages" src="https://github-readme-stats-three-gamma-58.vercel.app/api/top-langs/?username=kennss&layout=compact&langs_count=8&hide_border=true&bg_color=0A0A0A&title_color=F5B301&text_color=ECECEC" />
</div>

> *Privacy by architecture, not policy. Nothing leaves your device.*