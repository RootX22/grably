<p align="center"><img src="assets/logo.svg" alt="" width="88"></p>

<h1 align="center">Grably</h1>

<p align="center">Save videos and whole playlists to watch offline, at the size you choose.<br>
Windows and Mac, in English and Arabic.</p>

## Download

| | |
|---|---|
| **Windows 10 / 11** | [grably-setup.exe](https://github.com/RootX22/grably/releases/latest/download/grably-setup.exe) |
| **Mac (Apple silicon, M1 or newer)** | [Grably-mac.zip](https://github.com/RootX22/grably/releases/latest/download/Grably-mac.zip) |

Everything Grably needs is inside, so there is nothing else to install. Free, no account, no ads.

It is not signed with a paid certificate yet, so the first launch asks once: on Windows click
**More info**, then **Run anyway**; on a Mac right-click Grably in Applications and choose **Open**.

![Grably, looking up a video: quality tiles with their real sizes, and downloads filling up on the right](docs/grably-video-en-light.png)

## What it does

- **Every quality with its real size, before anything is saved.** Pick "Plays everywhere" for a file
  that opens on any phone, TV or player, or "Smaller files" for newer codecs at about half the size.
- **Whole playlists in one go**, saved numbered in a folder named after the playlist. Running the same
  playlist again later downloads only what is new or missing. A link to one video inside a playlist
  offers both: the whole playlist, or only that video.
- **Fast, and it shows what it is doing.** Reading a link takes a few seconds and says which step it is
  on; the download starts from what that reading found instead of reading the video again, and each
  file comes down over several connections at once.
- **Stop and resume.** A stopped or cut-off download picks up from where it stopped.
- **English and Arabic**, with the whole window mirrored for Arabic, light and dark following the system.

<p align="center"><img src="docs/grably-playlist-ar-light.png" alt="Grably in Arabic, showing a playlist of seven videos" width="720"></p>

## Updates

Grably checks for a new version when it opens. When there is one, a bar at the top says so, and
**Update now** downloads it, installs it and opens Grably again. Nothing to download by hand.

## In the terminal

The download includes the `grably` command, for scripts and for people who prefer typing.

- **Windows:** open a new terminal after installing, then run `grably`.
- **Mac:** link it once:

  ```sh
  sudo mkdir -p /usr/local/bin && sudo ln -sf /Applications/Grably.app/Contents/MacOS/Grably /usr/local/bin/grably
  ```

Then, for example:

```sh
grably info "https://www.youtube.com/watch?v=..."     # every quality with its real size
grably get "https://www.youtube.com/watch?v=..."      # download, 1080p by default
grably get PLAYLIST_LINK -q 720 -o ~/Videos/course   # a whole playlist at 720p
grably get --help                                     # every option
```

## Privacy

Grably sends one anonymous count a day so we know how many people use it: a random number made on
your computer when Grably first opens, the Grably version, your system (for example Windows 11), the
window's language, and how many downloads you started that day. No name, no account, no links, no
file names. The first time Grably opens it says this, with a button to turn it off; it can also be
turned off any time in Settings. The links you paste go only to the site they point to.

## Coming soon

**Grably for your browser.** Save the video you are watching with one click, without copying its link.
It is being prepared and will be released soon.

## Questions and problems

Open an issue: <https://github.com/RootX22/grably/issues>. Include the link you tried and what Grably said.

## License

Grably is free to download and use. All rights reserved: the source code is private, and copying,
changing or redistributing Grably needs written permission. See [LICENSE](LICENSE). The programs
included in the downloads keep their own licenses ([THIRD_PARTY.txt](THIRD_PARTY.txt)).

---

<p align="center">Made with ♥ by Mohamed Mohsen · <a href="https://github.com/RootX22">root0x0</a> from Egypt 🇪🇬</p>
