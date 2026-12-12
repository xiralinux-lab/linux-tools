# linux-tools

Small, practical Linux tools by Ben Santora, maker of [xiralinux](https://xiralinux.pages.dev),
a lightweight Debian 12 + Openbox live ISO. Each one is a single shell script, tested on Debian 12.

## Install one

Download the script, make it runnable and put it on your PATH:
```
chmod +x thermal-test && mv thermal-test ~/.local/bin/
```
Each script's first lines explain its usage. A full guide for each is linked below.

## The tools

| Tool | What it does |
|---|---|
| [`thermal-test`](thermal-test) | Checks a CPU after a thermal paste job: loads all cores for 30 seconds, then shows each core's peak temperature and the spread between them. Needs stress-ng and lm-sensors. [Guide](https://xiralinux.pages.dev/code/thermal-test/) |
| [`temps_record`](temps_record) | Log every CPU temperature reading from lm-sensors at a fixed interval on Linux, then print a per-sensor min / avg / max table. Saves the full log as CSV. [Guide](https://xiralinux.pages.dev/code/temps_record/) |
| [`temps_view`](temps_view) | Turn a temps_record CSV log into a color-coded HTML table of CPU temperatures and open it in the browser. [Guide](https://xiralinux.pages.dev/code/temps_view/) |
| [`vm`](vm) | A short QEMU/KVM wrapper: boot an ISO with nothing kept, install to a disk, run it, or run it in safe mode where changes are thrown away. [Guide](https://xiralinux.pages.dev/code/vm/) |
| [`gui-apps`](gui-apps) | List the GUI apps you installed yourself on Debian / Ubuntu (not the OS defaults), using apt-mark showmanual and .desktop launchers. [Guide](https://xiralinux.pages.dev/code/gui-apps/) |
| [`rec-gui`](rec-gui) | A no-frills Linux screen recorder with sound: ffmpeg + yad, one click to record, run it again to stop. H.264 video, lossless FLAC audio. [Guide](https://xiralinux.pages.dev/code/rec-gui/) |
| [`speak`](speak) | Offline text to speech on Linux: turn a text file into a polished MP3 with Piper, with voice choice and optional pitch drop. [Guide](https://xiralinux.pages.dev/code/speak/) |
| [`speak-gui`](speak-gui) | A small yad window for Piper text to speech on Linux: type or paste text, play it, pick a voice, save as MP3. [Guide](https://xiralinux.pages.dev/code/speak-gui/) |
| [`security-checkup`](security-checkup) | A plain-English security checkup for Debian, Ubuntu and Mint: updates, open ports, SSH, logins, accounts, startup items and devices on your network. Flags anything new since last time. [Guide](security-checkup.md) |

More: [xiralinux on SourceForge](https://sourceforge.net/projects/xiralinux/) · [Linux Labs on YouTube](https://www.youtube.com/@linux_labs)
