# linux-tools

Small, practical Linux tools by Ben Santora, maker of [xiralinux](https://xiralinux.pages.dev),
a lightweight Debian 12 + Openbox live ISO. Each one is a single shell script, tested on Debian 12.

## Install one

Download the script, make it runnable and put it on your PATH:
```
chmod +x thermal-test && mv thermal-test ~/.local/bin/
```
Each script's first lines explain its usage.

## The tools

| Tool | What it does |
|---|---|
| [`thermal-test`](thermal-test) | Checks a CPU after a thermal paste job: loads all cores for 30 seconds, then shows each core's peak temperature and the spread between them. Needs stress-ng and lm-sensors. |
| [`temps_record`](temps_record) | Log every CPU temperature reading from lm-sensors at a fixed interval on Linux, then print a per-sensor min / avg / max table. Saves the full log as CSV. |
| [`temps_view`](temps_view) | Turn a temps_record CSV log into a color-coded HTML table of CPU temperatures and open it in the browser. |
| [`vm`](vm) | A short QEMU/KVM wrapper: boot an ISO with nothing kept, install to a disk, run it, or run it in safe mode where changes are thrown away. |
| [`gui-apps`](gui-apps) | List the GUI apps you installed yourself on Debian / Ubuntu (not the OS defaults), using apt-mark showmanual and .desktop launchers. |
| [`rec-gui`](rec-gui) | A no-frills Linux screen recorder with sound: ffmpeg + yad, one click to record, run it again to stop. H.264 video, lossless FLAC audio. |
| [`speak`](speak) | Turn a text file into a natural, polished MP3 or WAV narration with Piper TTS, fully offline. The default British voice (Cori) is "tape slowed" 10% for a deeper, older-sounding voice without metallic artifacts. Optional flags set the pace (`-s`), the pause after each sentence (`-b`) and a pause at every line for verse (`-l`). Needs Piper (standalone, in ~/.local/share/piper) and ffmpeg. |
| [`speak-gui`](speak-gui) | A small window for `speak`: type or paste text, pick a voice and pace, then play it or save it as MP3/WAV. Needs `speak` on your PATH, plus yad and mpv. |
| [`security-checkup`](security-checkup) | A plain-English security checkup for Debian, Ubuntu and Mint: updates, open ports, SSH, logins, accounts, startup items and devices on your network. Flags anything new since last time. [Guide](security-checkup.md) |

More: [xiralinux on SourceForge](https://sourceforge.net/projects/xiralinux/)
