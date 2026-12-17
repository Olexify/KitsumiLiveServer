# Live subtitles from your own computer

Kitsumi can write subtitles for any video while you watch it, from the video's sound.
This small server does the listening on your own computer: free, private, no account and no key.
Nothing leaves your computer. The sound goes from your browser to this program and the text comes back.

## The easy way (Windows)

1. Download [Kitsumi-Live-Server-Setup.cmd](https://github.com/Olexify/KitsumiLiveServer/releases/latest/download/Kitsumi-Live-Server-Setup.cmd) and double-click it.
2. Windows may say it protected your PC, because the file is new and not signed: press **More info**, then **Run anyway**.
   The file is plain text: right-click it and choose Edit to read everything it does.
3. Choose the folder and the languages you will use, press **Install** and wait. Python and the speech library are downloaded into that one folder
   (about 3 GB plus 1.5 GB for each model with an NVIDIA graphics card, about 1.5 GB without). Nothing else on the computer is changed.
4. Open **Kitsumi Live Server** on the desktop. When its window says **Ready**, go to **Connect Kitsumi** below.
5. When you are done, close its window, or open the same icon again: both stop the server. Only one server runs at a time, and it does not start with Windows.

![The setup window: the folder, the languages and the Install button](pictures/setup.png)

The window shows what the server does:

![The server's window: Ready, the address, the list of speech models](pictures/app-window.png)

Under **Speech models** you install, choose and remove models at any time, and see the folder they are kept in. **Automatic** picks the right one by language.

Without the desktop icon, open `Kitsumi Live Server.exe` in the folder you chose. The setup makes it on your computer from the text in the setup file, with
Windows' own compiler. Where that is not allowed, `Start Kitsumi live server.cmd` does the same in a terminal.

To remove it, run the setup again and press **Remove it**, or delete the folder and the shortcut. The setup is new: if it stops, tell us on
[Discord](https://discord.gg/UpmNHxT7PF) what it said. The source is at
[github.com/Olexify/KitsumiLiveServer](https://github.com/Olexify/KitsumiLiveServer).

## The easy way (Linux and Mac)

For Linux (x86_64 or arm64) and Macs with an Apple chip (macOS 14 or newer). There is no window here: the setup and the server run in a terminal.

New in 1.9. Tested on Linux without a graphics card; not yet tested on a Mac or on Linux with an NVIDIA card. If something goes wrong there, please open an issue.

1. Download `Kitsumi-Live-Server-Setup.sh` from [the release page](https://github.com/Olexify/KitsumiLiveServer/releases/latest).
   It is plain text: open it in any editor to read everything it does.
2. Open a terminal in the folder it was saved to and run:

```
sh Kitsumi-Live-Server-Setup.sh
```

3. Everything goes into one folder, `KitsumiLiveServer` in your home folder (about 1.5 GB, or 5 GB on Linux with an NVIDIA graphics card).
   For another place, write the folder after the file name. No administrator rights are needed.
4. Start the server with the command the setup shows at the end. On a Mac you can also double-click `Start Kitsumi live server.command` in that folder.
5. When it says `http://localhost:8000/v1`, go to **Connect Kitsumi** below. Ctrl+C, or closing the terminal, stops it.

On a Mac the processor does the listening, with the `small` model. To remove it all, delete the folder.

## By hand (Windows, Mac, Linux)

### What you need

- Python 3.9 or newer ([python.org](https://www.python.org/downloads/)).
- About 2 GB of disk space for the speech model (downloaded once, on the first start).
- An NVIDIA graphics card with 4 GB or more is best: a line is ready in under a second.
  Without one the server uses the processor: pick the `small` model (see below) and a line takes about
  two seconds on a recent laptop.

### Set it up (once)

**1.** Get `whisper_server.py`: the download link at the top of this page, or the file beside this guide.
Put it in any folder.

**2.** Install the speech library. Open a terminal (on Windows: PowerShell) and run:

```
pip install faster-whisper
```

**3.** Only with an NVIDIA graphics card, also run:

```
pip install nvidia-cublas-cu12 nvidia-cudnn-cu12
```

### Start it

In the folder with the file, run:

```
python whisper_server.py
```

The first start downloads the model. When you see
`Kitsumi whisper server: http://localhost:8000/v1 ...` it is ready. It also says whether it runs on the
graphics card or the processor. Leave the window open while you watch; Ctrl+C stops it.

## Connect Kitsumi

1. Open a page with a video and open Kitsumi.
2. Watch tab -> **Local file** -> **Live subtitles from the video's sound**.
3. Who listens: **Your own computer**. The address `http://localhost:8000/v1` is filled in already. Leave the key empty.
4. Press **Live generate on this page** and play the video.

![The live subtitles panel in Kitsumi](pictures/kitsumi-panel.png)

Kitsumi sends the language you are learning, so set that first.

## Models

With an NVIDIA graphics card the server picks the model by the language Kitsumi sends:

| Language | Model | Size |
|---|---|---|
| Japanese | `kotoba-tech/kotoba-whisper-v2.0-faster` (Japanese only, the most accurate for Japanese) | 1.5 GB |
| Every other language | `large-v3-turbo` | 1.6 GB |

One model is in memory at a time; changing the language takes a few seconds once. A model you have not
downloaded yet is fetched on its first use, and the other one answers until it is there.
Without a graphics card every language uses `small` (0.5 GB): the bigger models are too slow on a processor.

In the Windows app you change this under **Speech models**. It also offers `large-v3` (3 GB, every language, fewer mistakes but slower;
for a graphics card with 6 GB or more).

To use one model for everything, name it after the file name (the port can follow):

```
python whisper_server.py small
python whisper_server.py large-v3-turbo 8123
```

To keep the models in a folder of your choice, set `WHISPER_MODELS` to that folder before starting.

## Keep what you made

**Save the lines (.srt)** in the same panel keeps the subtitle file, for your own use. It was made by a machine, so it
has mistakes, and the words in it belong to the people who made the show.

## Questions

- **Is it safe?** The server answers only programs on your own computer (address 127.0.0.1), and it refuses
  requests that come from web pages. It is one short file; read it before you run it.
- **What goes over the internet?** While it runs: nothing, the server talks only to your own browser. Setting it
  up downloads Python, the speech library and the model from GitHub, PyPI and Hugging Face, which see your
  internet address as with any download.
- **"No usable NVIDIA graphics card"**: the server went on with the processor. With an NVIDIA card, install
  the two packages from step 3 and update the card's driver. On Linux the folders of those packages must also
  be on `LD_LIBRARY_PATH` (see the faster-whisper page).
- **Lines are slow or late**: use a smaller model, or in Kitsumi set the pace to "In bigger pieces".
- **Port 8000 is taken**: a server already runs (only one can), or another program uses that port. For another program, start with another port (`python whisper_server.py large-v3-turbo 8123`) and use it
  in the address.
- **A server on another computer** (a home server, a rented graphics card): on its own the server answers only
  on `localhost`. To reach it from elsewhere, start it with a key of your choice (16+ random characters) in `KITSUMI_KEY`
  (`KITSUMI_KEY=long-random-text python whisper_server.py`), put it behind HTTPS (a tunnel such as Cloudflare
  Tunnel, or your own proxy), and in Kitsumi enter that address with `/v1` at the end and the same key in the key
  field. Every request without the key is refused. The sound of your video then goes to that computer.
  Google Colab's free tier does not allow running a web service through a tunnel, so we don't recommend it.
  Kitsumi also works with any other service that speaks OpenAI's transcription API
  (`POST <address>/audio/transcriptions`).

## Credits and licences

[faster-whisper](https://github.com/SYSTRAN/faster-whisper) (MIT) runs OpenAI's Whisper models (MIT).
Kotoba-Whisper is by Kotoba Technologies (MIT). With an NVIDIA graphics card, NVIDIA's own libraries are
installed under NVIDIA's licence. Everything that gets downloaded is listed with its licence in
[THIRD-PARTY-NOTICES.md](https://github.com/Olexify/KitsumiLiveServer/blob/main/THIRD-PARTY-NOTICES.md).
Kitsumi Live Server itself is free to use, not open source
([LICENSE](https://github.com/Olexify/KitsumiLiveServer/blob/main/LICENSE)).
