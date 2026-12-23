<div align="center">

<img src="images/icon.png" width="112" alt="KovaaK's Companion">

# KovaaK's Companion

See every KovaaK's run again in 3D, find out what your aim is doing, and know what to play next.

**[Download for Windows](https://github.com/ishanzolo/kovaaks-companion-downloads/releases/latest/download/kovaaks-companion-windows-x64.zip)** &nbsp;·&nbsp; [What's new](https://github.com/ishanzolo/kovaaks-companion-downloads/releases/latest) &nbsp;·&nbsp; [How to install](#install-or-update)

<sub>Windows 10 and 11 (64-bit), with KovaaK's from Steam</sub>

<img src="images/replay.png" alt="A run replayed in 3D, with the path of the crosshair, the aim speed and the key numbers">

</div>

## What it looks like

<table>
<tr>
<td width="50%" valign="top"><img src="images/heatmap.png" alt="Heatmap of where the shots landed on the target"><br><b>Aim</b><br>Where your shots land on the target, and which way you miss.</td>
<td width="50%" valign="top"><img src="images/benchmarks.png" alt="Voltaic benchmark page with sample scores"><br><b>Benchmarks</b><br>Your rank, and the scenario that raises it the most. <i>(Sample scores.)</i></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="images/home.png" alt="Home page with today's training and the calendar"><br><b>Home</b><br>What to play today, your last run and a training calendar.</td>
<td width="50%" valign="top"><img src="images/coach.png" alt="AI Coach page with five runs picked"><br><b>AI Coach</b><br>Pick some runs and ask an AI what to work on.</td>
</tr>
</table>

## What it does

- **Replays:** every run you play with the Companion open is recorded and rebuilt in 3D. Step from kill to kill or miss to miss, and compare a run with your best or a friend's.
- **What to fix:** accuracy, reaction, smoothness, overshooting and more for each run, with the one thing to work on next.
- **Benchmarks:** 157 of them, including Voltaic, Viscose, TSK, Aimerz+ and Revosect, each ranked by its own rules. New seasons show up on their own, and you can add any other benchmark published in KovaaK's.
- **Progress:** how your score, accuracy and aim change over days and months.
- **AI Coach:** works with Antigravity, Claude Code, Claude, Gemini and ChatGPT.
- **Sensitivity guide:** compares how you play at the sensitivities you have used.
- **Easier or harder scenarios:** make your own copy of a scenario with bigger, smaller, faster or slower targets.
- **Share runs:** save a run as a small file, and a friend can watch it in their Companion.
- **Themes:** pick a look, change its colors, and trade themes with friends.

<div align="center">
<img src="images/themes.png" width="85%" alt="The same replay in four themes">
</div>

## How it works

1. **It watches while you play.** 500 times a second it reads where you are looking and where the targets are, and it takes in your mouse movement at up to 1000 times a second.
2. **It checks itself against KovaaK's.** When the run ends, the recording is lined up with the results KovaaK's saves (`Stats.csv` and `.perf`).
3. **It rebuilds the run.** Your crosshair is projected onto each target in 3D. That gives the replay, the heatmap and the direction of every miss.
4. **It breaks down your aim.** Each movement is split into the first flick and the small fixes after it, then measured for speed, reaction and smoothness.

It is a native Windows program written in Rust.

## Safety and privacy

- **It only reads the game.** It never writes to KovaaK's memory, injects nothing and never moves your mouse or clicks for you.
- **It changes KovaaK's files only if you ask:** your sens and DPI settings, and the scenario copies you make.
- **Your runs stay on your PC,** unless you share one or send some to an AI. The Companion goes online by itself only to look for new versions and new benchmarks.
- **It is for KovaaK's only.** Don't use it with multiplayer games that have anti-cheat. Use it at your own risk.

## Install or update

1. If the Companion is open, close it, and KovaaK's too.
2. **[Download the zip](https://github.com/ishanzolo/kovaaks-companion-downloads/releases/latest/download/kovaaks-companion-windows-x64.zip)**, right-click it, choose **Extract All**, then open the extracted folder.
3. Double-click `Install.bat`. If you already have the Companion, this updates it; your runs and settings are kept.

From version 1.2.1 on, the Companion updates itself: when a new version is out, press **Update to …** at the top of it.

If Windows says "Windows protected your PC", that is because the program isn't signed: **More info**, then **Run anyway**.

To get an email when a new version is out: **Watch**, **Custom**, then tick **Releases** at the top of this page.

## Credits

Built on code from the open-source **KovaaK's Route 3 Telemetry** project, used under the MIT License. The benchmark list and ranking rules follow [EVXL](https://evxl.app). All licences are in the zip.

Unofficial: not affiliated with or endorsed by KovaaK's, Voltaic or EVXL.
