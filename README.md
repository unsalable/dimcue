<br>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo.svg">
    <img src="images/logo-light.svg" alt="Dimcue" height="76">
  </picture>
</p>

<p align="center">
  Watch the shows and movies on your computer and phone in their own quality.<br>
  Dimcue finds the subtitles in your language and lines them up with the voices.
</p>

<p align="center">
  <a href="https://github.com/unsalable/dimcue/releases/latest/download/Dimcue-setup.exe">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/windows.svg">
      <img src="images/windows-light.svg" alt="Download for Windows" height="60">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://github.com/unsalable/dimcue/releases/latest/download/Dimcue.dmg">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/mac.svg">
      <img src="images/mac-light.svg" alt="Download for Mac" height="44">
    </picture>
  </a>
  <a href="https://github.com/unsalable/dimcue/releases/latest/download/Dimcue.ipa">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/iphone.svg">
      <img src="images/iphone-light.svg" alt="Download for iPhone" height="44">
    </picture>
  </a>
  <a href="https://github.com/unsalable/dimcue/releases/latest/download/Dimcue.AppImage">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/linux.svg">
      <img src="images/linux-light.svg" alt="Download for Linux" height="44">
    </picture>
  </a>
</p>

<p align="center">
  <sub>Free. Setup is a little different on Mac, iPhone, and Linux: <a href="#install">see the steps</a>. <a href="https://github.com/unsalable/dimcue/releases/latest">What's new?</a></sub>
</p>

<br>

<p align="center">
  <img src="images/library.webp" alt="The Dimcue library: the last movie you watched on top, and the ones you can pick up below it" width="100%">
</p>

## You don't look for subtitles

Open an episode and Dimcue works out which show and which episode it is, asks several sources at once, and brings the subtitles that suit your file best. If they are out of step, it listens to the voices and fixes the timing. Choose a first and a second language, or switch to any other while you watch.

<p align="center">
  <img src="images/player.webp" alt="The player with English subtitles and the list of subtitles that were found" width="100%">
</p>

## Make them yours

Move the subtitles in the preview and pull their sides to change the size. Choose the font, the color, the outline, a shadow, or a box behind the text.

<p align="center">
  <img src="images/appearance.webp" alt="The subtitle appearance settings: yellow subtitles on a preview of the movie, with color, size, and font below" width="100%">
</p>

## Who is that?

Pause, and Backstage shows who is in the scene and who they play. Pick someone to read about them, or to jump to their other scenes. Scenes you haven't watched yet stay hidden, so nothing is spoiled.

<p align="center">
  <img src="images/backstage.webp" alt="A paused movie with the two actors in the scene listed on the left, with the names of their characters" width="100%">
</p>

Faces are compared with photos of that title's cast on your own computer. No picture leaves it. You can turn Backstage off in Settings.

## Keep it in the corner

Press **P**, and the movie shrinks into a small window that stays on top while you do something else.

## On your TV

Press the cast button in the player to send the movie to a Chromecast or a smart TV on the same network. On Windows, if the TV can't play the file, Dimcue converts it as you watch, with your subtitles in the picture. You can also mirror the whole screen there.

## In your language

The app speaks English, Turkish, Spanish, French, German, and Portuguese. It asks which one you want the first time you open it. Subtitles can be found in more than 40 languages.

<sub>The Windows and Linux apps have all of this. The Mac and iPhone apps have Backstage and the subtitle settings; they are in Turkish for now, and don't have TV playback or the mini player yet.</sub>

## Install

### Windows

Windows 11, 64-bit.

1. Download and run [Dimcue-setup.exe](https://github.com/unsalable/dimcue/releases/latest/download/Dimcue-setup.exe).
2. The app isn't signed yet, so Windows may show a warning: choose **More info**, then **Run anyway**.
3. Pick your language and the folder with your shows and movies. Posters and subtitles come by themselves.

New versions come by themselves too. Dimcue checks each time you open it.

### Mac

macOS 26 or later, Mac with Apple silicon.

1. Open [Dimcue.dmg](https://github.com/unsalable/dimcue/releases/latest/download/Dimcue.dmg) and drag Dimcue to Applications.
2. The first time, your Mac says it can't verify the app. Go to **System Settings › Privacy & Security**, scroll to the bottom, and choose **Open Anyway**.

For a new version, download the same file and drag it over the old one.

### iPhone

iOS 26.1 or later. Dimcue isn't on the App Store; you install it with your own Apple Account:

1. Download [Dimcue.ipa](https://github.com/unsalable/dimcue/releases/latest/download/Dimcue.ipa) to your computer.
2. Connect the phone with a cable and install the file with [Sideloadly](https://sideloadly.io). It asks for your Apple Account.
3. On the phone, trust your account in **Settings › General › VPN & Device Management**, and turn on **Settings › Privacy & Security › Developer Mode**.

Put your videos in the Dimcue folder in the Files app, or choose a folder or a connected drive. With a free Apple Account the app opens for 7 days; after that, install it again the same way.

### Linux

64-bit. Ubuntu 24.04, Debian 13, Fedora 40, and later.

- **Any distribution:** download [Dimcue.AppImage](https://github.com/unsalable/dimcue/releases/latest/download/Dimcue.AppImage), make it executable with `chmod +x Dimcue.AppImage`, and open it. This one updates itself.
- **Ubuntu, Debian, Mint:** download [Dimcue.deb](https://github.com/unsalable/dimcue/releases/latest/download/Dimcue.deb) and run `sudo apt install ./Dimcue.deb`.
- **Fedora:** download [Dimcue.rpm](https://github.com/unsalable/dimcue/releases/latest/download/Dimcue.rpm) and run `sudo dnf install ./Dimcue.rpm`.

The packages don't update themselves; install new versions the same way.

## Good to know

- **Which files does it open?** MKV, MP4, MOV, AVI, WebM, TS, WMV, and more. H.264, H.265, AV1, VP9; Dolby, DTS, and FLAC audio. On your computer nothing is compressed again; your graphics card does the work.
- **Does it come with movies or shows?** No. Dimcue only plays the files on your device. It doesn't host or download any.
- **What does it send out?** To find subtitles, it sends the name, size, and a short fingerprint of the file to the subtitle sources that are on. For posters and cast it asks Cinemeta, TVmaze, Wikidata, and Wikipedia about the title. If you add your own TMDB or ACRCloud key, it asks them too; ACRCloud gets 12 seconds of sound, only when you ask for the name of a song. You can turn sources and Backstage off in Settings.

<br>

<sub>Dimcue is closed source. The licenses of the open source works in it are in the licenses file of each release. In the Mac and iPhone versions the video engine is built into the app; as the LGPL asks, we give anyone who wants it the object files needed to relink Dimcue with a modified engine: just open an issue. The films in the screenshots are the Blender Foundation's open movies <a href="https://studio.blender.org/films/sintel/">Sintel</a>, <a href="https://studio.blender.org/films/tears-of-steel/">Tears of Steel</a>, and <a href="https://studio.blender.org/films/big-buck-bunny/">Big Buck Bunny</a> (CC BY 3.0), <a href="https://commons.wikimedia.org/wiki/File:SpringOpenMovie-aplha.jpg">Spring</a> (CC BY-SA 4.0), and <a href="https://commons.wikimedia.org/wiki/File:Cary_Grant_and_Audrey_Hepburn_in_Charade_2.jpg">Charade</a> (1963, public domain). The photos of the actors are from Wikimedia Commons: <a href="https://commons.wikimedia.org/wiki/File:Cary-grant-lead.jpg">Cary Grant</a> and <a href="https://commons.wikimedia.org/wiki/File:Audrey_Hepburn_in_1966.jpg">Audrey Hepburn</a> (Anefo, CC BY-SA 3.0 NL).</sub>
