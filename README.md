<div align="center">

# Telebisyon

### A calm, fast home screen for Android TV, that you can run from your phone.

Your apps, your photos and a clock on the TV. Messages, wallpapers, a remote, a game controller for RetroArch and Home Assistant control from any phone on your Wi-Fi.

[![Latest release](https://img.shields.io/github/v/release/knznepo/telebisyon?label=download&color=black)](https://github.com/knznepo/telebisyon/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-black)](LICENSE)
[![Forked from TV Detox](https://img.shields.io/badge/forked_from-TV_Detox-555)](https://github.com/Ansub/tv-detox)

<img src="docs/home-screen.png" alt="The Telebisyon home screen" width="100%">

</div>

Telebisyon is a fork of [**TV Detox**](https://github.com/Ansub/tv-detox) by Ansub Khan. It keeps TV Detox's home screen and adds a web page you open on your phone, your own photos, messages, a phone remote and game controller, and smart home control.

Looking for the **TV cleanup** (turning off bloatware, ads and sponsored rows) or help with a **specific TV brand**? That's TV Detox's part. See [TV Detox's README](https://github.com/Ansub/tv-detox#readme).

## What Telebisyon adds

- **Your own photos** as wallpaper, shuffled on a timer, plus a **photo frame** when the TV sits idle.
- **A web page on the TV** (`http://<TV_IP>:7979`) for any phone or computer on your Wi-Fi: a live copy of the home screen whose tiles open on the TV, a message sender, a wallpaper manager and a **file manager** for the TV's storage and USB drives. It can sit behind a **PIN**.
- **Messages** over whatever is playing, compatible with PiPup, with an optional chime.
- **A remote on your phone or computer:** arrows, OK, Back, Home, volume, play/pause and power.
- **A game controller for RetroArch** on your phone: NES, SNES, Sega Genesis, Game Boy, Game Boy Advance, N64 and PlayStation layouts, or **Mobile**, where you move with a D-pad or stick, or by tilting the phone, like a phone game. Up to 4 players.
- **NEKPLIK** (optional): your own movies and series in a streaming-app style, from a USB drive, a hard disk, a computer or a phone on the Wi-Fi, with search, collections and subtitles. A phone or computer sharing them also serves NEKPLIK to any browser on the Wi-Fi. See [nekplik/](nekplik/README.md).
- **Call the TV** from a phone's browser, with video or audio only. It plays on the TV straight away, over whatever is on: the show keeps playing, turned down while you talk. Nobody has to answer. Audio only works like an intercom, with hold to talk.
- **Home Assistant control**: what's playing, pause and play, volume, open an app.
- **Banners for phone apps** that don't come with one, so every tile matches.
- **An account avatar** next to the network icon.
- **A clock that keeps itself right**: internet time and your time zone.
- **One-step setup** with `setup.sh`: install everything, or choose what to add and remove. No build tools needed.

<table>
<tr>
<td width="60%" valign="top"><img src="docs/web-home.jpg" alt="The TV's home screen in a computer's browser"><br><sub>The TV's home screen in a browser. Tap a tile to open it on the TV.</sub></td>
<td width="40%" valign="top"><img src="docs/web-phone.jpg" alt="The same page on a phone"><br><sub>The same page on a phone.</sub></td>
</tr>
<tr>
<td valign="top"><img src="docs/web-files.jpg" alt="The file manager"><br><sub>Files on the TV and USB drives.</sub></td>
<td valign="top"><img src="docs/web-wallpapers.jpg" alt="The wallpapers page"><br><sub>Wallpapers, shuffle and the photo frame.</sub></td>
</tr>
<tr>
<td colspan="2" valign="top"><img src="docs/web-pad.png" alt="The game controller page on a phone held sideways, with the SNES layout"><br><sub>Your phone as a game controller for RetroArch on the TV, here with the SNES layout. Also NES, Sega Genesis, Game Boy, Game Boy Advance, N64 and PlayStation.</sub></td>
</tr>
</table>

## Download and install

You need a computer on the same Wi-Fi as the TV, only for setup. After that, everything works from your phone.

**1. Get the TV ready.** On the TV, open **Settings → Device Preferences → About** and press **Build** 7 times until it says you're a developer. Then in **Developer options**, turn on **USB debugging** (and **Network debugging** if you see it). Note the TV's IP address from **Settings → Network & Internet**, for example `192.168.1.50`.

> Chromecast with Google TV and other newer Google TVs only have **Wireless debugging**, which needs pairing first. See [TV Detox's developer mode help](https://github.com/Ansub/tv-detox#help).

**2. Install adb** on the computer:

| Computer | Command |
|---|---|
| Mac | `brew install android-platform-tools` (with [Homebrew](https://brew.sh)) |
| Linux | `sudo apt install adb curl` |
| Windows | Follow the Windows steps in [GUIDE.md](GUIDE.md) |

**3. Download Telebisyon.** Get **Source code (zip)** from the [latest release](https://github.com/knznepo/telebisyon/releases/latest) and unzip it.

**4. Install it.** In a terminal, in the unzipped folder:

```sh
sh setup.sh 192.168.1.50
```

It asks what to do:

- **1 Install everything:** the home screen, the phone pages, the Files page, the remote, the TV's clock, the photos in the `wallpapers` folder and [NEKPLIK](nekplik/README.md). It asks for a PIN for the phone pages (recommended; Enter for none).
- **2 Choose:** a list to tick and untick. What's on the TV already is ticked; untick it to remove it. It shows what it will add and remove, and asks before it changes anything.

```
  [x] 1  Home screen       Telebisyon itself; everything but the clock and NEKPLIK needs it
  [x] 2  Phone pages       the TV's web page: messages, wallpapers, Home Assistant
  [ ] 3  PIN               the phone pages ask for a PIN
  [x] 4  Files page        the TV's storage and USB drives from a browser
  [x] 5  Remote            arrows, OK, Back and Home on the /remote page
  [x] 6  Clock             network time and your time zone
  [x] 7  Wallpapers        copies the pictures in ./wallpapers
  [ ] 8  NEKPLIK           movies and series from USB drives and computers
```

Run it again any time to add or remove something; what you keep is updated.

- The first time, the TV asks **"Allow USB debugging?"**. Tick **Always allow**, press **OK**, and run the command again if it stopped.
- **Without the questions**, for scripts: `ALL=1 sh setup.sh 192.168.1.50` installs everything, or name what you want: `PIN=123456 FILES=1 REMOTE=1 NEKPLIK=1 sh setup.sh 192.168.1.50`. With these it only adds, never removes.

**5. Make it open with the Home button.** This depends on your TV:

| Your TV | What to do |
|---|---|
| **Android TV** (older Sony, Philips, Xiaomi, TCL, projectors) | Nothing more. `setup.sh` asks to turn off the TV's own home screen: answer **y**. |
| **A TV with Google TV** (Sony BRAVIA from 2021, TCL, Hisense and others with the Google TV "For you" screen) | Home keeps opening Google TV. Run setup again with: `GOOGLE_TV=1 YES_SETUP=1 sh setup.sh 192.168.1.50` |
| **Chromecast with Google TV, Google TV Streamer** | Leave it as it is: Home opens Google TV, and you open Telebisyon from the apps row. Everything on your phone still works. |

`GOOGLE_TV=1` turns off (never deletes) Google TV's home screen, and `YES_SETUP=1` also turns off Google TV's setup app if it then takes over Home, which is what Sony BRAVIA needs. Before you use them:

- **Only if you're connected over USB, or with Network debugging (port 5555).** Turning Google TV's home off has left some Google TVs stuck restarting; this way you can always reconnect and run `sh undo.sh 192.168.1.50` to turn everything back on. Over Wireless debugging (pairing code), the connection can drop, so don't.
- You lose Google TV's own home: "For you" recommendations, profiles and the Google TV rows. Your apps and the Play Store keep working.
- If it says it's leaving the setup app on because it saved your Wi-Fi, do what it says: forget your Wi-Fi on the TV, join it again, then run it again.
- Afterwards, restart the TV once and check it starts normally.

**6. Turn debugging off** in **Developer options** when you're done. While it's on, other devices on your network can ask to control the TV. Turn it back on only to update or undo.

[**GUIDE.md**](GUIDE.md) has the same steps in more detail for **Mac, Linux and Windows**.

> [!WARNING]
> **Use it at your own risk:** it turns off system apps, and a few TVs got stuck at the logo or kept restarting. **OLED TVs:** keep the screensaver on so a still picture doesn't burn into the screen. See [TV Detox's notes and warnings](https://github.com/Ansub/tv-detox#notes-and-warnings).

## Use it

### On the TV

| To… | Do this |
|---|---|
| Open an app | Select it and press **OK** |
| Move, replace or remove an app | Hold **OK** on it |
| Add an app | **Add app** tile |
| Rename an HDMI input | Hold **OK** on it |
| Change the wallpaper | **Settings** tile → **Wallpaper** |
| Leave the photo frame | Press any button |

<a id="web-page"></a>
### From a phone or computer on the same Wi-Fi

| Open… | To… |
|---|---|
| `http://<TV_IP>:7979` | See the TV's home screen and tap an app to open it on the TV |
| `http://<TV_IP>:7979/message` | Send a message that pops up over whatever is playing |
| `http://<TV_IP>:7979/wallpapers` | Upload photos, pick the wallpaper, shuffle them, set up the photo frame and your profile picture |
| `http://<TV_IP>:7979/files` | Browse the TV and USB drives, upload, download, rename, delete and install APKs. Off until you run `sh files.sh <TV_IP>` |
| `http://<TV_IP>:7979/remote` | The TV's remote: arrows, OK, Back, Home, volume, play/pause and power. Arrows need `sh remote.sh <TV_IP>` once |
| `http://<TV_IP>:7979/call` | Call the TV with video or audio only. It plays on the TV straight away |
| `http://<TV_IP>:7979/pad` | Play RetroArch games with your phone as the controller. Turn on RetroArch's Network RetroPad once |

Tip: add these to your phone's home screen (in the browser's Share menu, choose **Add to Home Screen**).

## FAQ

<details>
<summary><b>How do I use my own photos?</b></summary>
<br>

Upload them on `http://<TV_IP>:7979/wallpapers`, or put them in the `wallpapers` folder and run `sh wallpapers.sh <TV_IP>`. On the TV, pick one under **Settings → Wallpaper**, after the fourteen colour gradients. JPEG, PNG, WebP, BMP or GIF; a landscape picture the size of the screen fits best. With two or more, the list ends with **Shuffle pictures**.

**Photo frame:** when Home sits untouched for a while (5 minutes unless you change it on the web page), your pictures go by full screen with a big clock. Any button brings Home back. Set it to **Off** on the web page if you don't want it. If the TV's own screensaver starts first, set it later in the TV's settings.

The sample photos in `wallpapers/` are from Unsplash; see [credits](#credits).

</details>

<details>
<summary><b>Can I put the web pages behind a PIN?</b></summary>
<br>

Yes: `sh pin.sh <TV_IP> 123456` (4 or more digits or letters; longer is safer). Each browser asks for it once. After 5 wrong tries, no more are accepted for a minute. `sh pin.sh <TV_IP> off` removes it, and a new PIN signs every browser out. Without a PIN, anyone on your Wi-Fi can open the pages.

Messages (`POST /notify`) never need the PIN, so PiPup senders keep working. Everything else does: scripts and Home Assistant send it as an `X-Pin` header.

To turn the web page off completely: `sh messages.sh <TV_IP> off`.

</details>

<details>
<summary><b>How does the file manager work?</b></summary>
<br>

It's off until you turn it on, because it can see and delete what's on the TV:

```sh
sh pin.sh <TV_IP> 123456      # a PIN first (recommended)
sh files.sh <TV_IP>           # turn the Files page on (off: sh files.sh <TV_IP> off)
```

Then on `http://<TV_IP>:7979/files`: browse the TV's storage and any USB drive or memory card, upload by dragging files onto the page, open or download, rename, delete, make folders, and install an APK (someone still has to press **Install** on the TV; Android requires it). It only reaches shared storage, not other apps' private data.

</details>

<details>
<summary><b>Can I send messages to the TV, like PiPup?</b></summary>
<br>

Yes. Use the web page, or `sh send.sh <TV_IP> "Title" "Message"`. A message shows in a corner over whatever is playing and goes away by itself (after 30 seconds unless you choose otherwise).

<img src="docs/web-message.jpg" alt="The message page on a phone" width="300">

```sh
DURATION=10 POSITION=4 sh send.sh <TV_IP> "Dinner" "It's ready"     # centred, for 10 seconds
SOUND=1 sh send.sh <TV_IP> "Door" "Someone's here"                  # with a chime
IMAGE=http://camera.local/snap.jpg sh send.sh <TV_IP> "Front door" ""
BOX=0 IMAGE_SIZE=50 IMAGE=https://example.com/logo.png sh send.sh <TV_IP> "" ""   # floating, half the screen wide
sh send.sh <TV_IP> --cancel                                          # take it away early
```

**Floating pictures:** turn off **Box behind it** on the web page (or `BOX=0`) and a transparent PNG floats on the screen with no card around it; text gets a shadow instead. **Picture size** (or `IMAGE_SIZE`, in percent of the screen's width) goes from small up to full screen.

It speaks PiPup's API on port 7979 (`POST /notify` with `title`, `message`, `duration`, `position`, colours, sizes and `media.image.uri`, plus `"sound": true` for the chime, `"box": false` and `"imageSize": 50`), so anything already set up for PiPup works as it is.

</details>

<details>
<summary><b>Can I watch my own movies from a USB drive?</b></summary>
<br>

Yes, with **NEKPLIK**, an optional app in the [nekplik/](nekplik/README.md) folder: `sh nekplik/nekplik.sh <TV_IP>` installs it. It plays from a USB drive or hard disk in the TV, or over the Wi-Fi from a computer (**NEKPLIK Share** for Mac and Windows) or an Android phone with the drive plugged in (**NEKPLIK Share for Android**). Either share also serves NEKPLIK to any browser on the Wi-Fi; from a Mac or Windows computer with ffmpeg, videos a browser can't play are converted while they play. Put a **Movies** and a **Series** folder on the drive, one folder per movie or series with the video, a `poster.jpg`, a `background.jpg` (and, if you like, a wide `poster-l.jpg` for the Continue watching and Recently added cards) and an `info.json` (only a title and a description are needed). A series has a folder per season, with the episodes in it as files or a folder each. It shows them in rows like a streaming app, with search and collections, remembers where you stopped, and plays subtitles and the next episode. Plug the drive in and they appear.

Once it's installed, NEKPLIK sits at the end of the apps row on the home screen, like any app. On a phone, the TV's web page gets a **NEKPLIK library** tile: a page listing everything found on the drives, and what needs fixing. How to arrange a drive: [nekplik/docs/library.md](nekplik/docs/library.md).

> **Disclaimer:** NEKPLIK is a personal media library and playback application. It does not provide, host, distribute, or include copyrighted movies or television shows. Users are responsible for ensuring that the media they access through the application is legally obtained and used.

</details>

<details>
<summary><b>Can I use my phone as the remote?</b></summary>
<br>

Yes: the **Remote** tab on the TV's web page (`http://<TV_IP>:7979/remote`), on a phone or a computer.

| Button | What it does |
|---|---|
| **Arrows** and **OK** | Like the remote's. Hold an arrow to keep going. |
| **Back**, **Home** | Home opens Telebisyon. |
| **Volume −**, **Volume +**, **Mute**, **Play/Pause** | For whatever is playing. |
| **Power** | Opens the TV's power menu: pick **Turn off** with the arrows. Turning the TV back on needs its own remote: a sleeping TV doesn't answer the web page. |

On a computer, the keyboard works as the remote too: the arrow keys, **Enter** for OK, **Backspace** for Back, **+** and **−** for volume.

**Turn it on once:** volume and play/pause work straight away. Everything else needs the remote's accessibility service, which only adb (or the TV's Accessibility settings) can turn on:

```sh
sh remote.sh <TV_IP>          # on (or REMOTE=1 with setup.sh)
sh remote.sh <TV_IP> off      # off
```

- **Set a PIN** (`sh pin.sh <TV_IP> 123456`): without one, anyone on your Wi-Fi can press buttons on the TV.
- On **Android 13 and newer** (like recent Sony and Google TV), the arrows press the real keys and work everywhere. On older TVs, like a Mi Box on Android 9, Android doesn't let an app press keys, so the remote moves the highlight itself: that works in most apps, but some that draw their own screens (YouTube, say) may not follow.
- **Why no trackpad or mouse pointer:** TVs ignore pretend taps (they have no touchscreen), and TV apps are made to be moved around with the highlight, so a pointer couldn't click in most of them.
- The remote's accessibility service only acts when the page asks. It reads the screen only on TVs before Android 13, to move the highlight.

</details>

<details>
<summary><b>Can I use my phone as a game controller?</b></summary>
<br>

Yes, for **RetroArch** on the TV: open `http://<TV_IP>:7979/pad` (or **Game controller** on the web page's home, which shows once RetroArch is installed), and turn the phone sideways.

- **Pick the console** at the top: **NES**, **SNES**, **Sega Genesis / Mega Drive**, **Game Boy**, **Game Boy Advance**, **N64** or **PlayStation**, or **Mobile (tilt or touch)**. Each shows that console's buttons, sent the way RetroArch's cores for it expect: the Sega's A, B and C, the N64's Z and C buttons, the PlayStation's △ ○ ✕ □ and sticks.
- **Mobile (tilt or touch)** plays retro games like phone games: move with your thumb, or by leaning the phone, or both, and press **A**, **B**, **X**, **Y**, **L**, **R**, **Start** and **Select** on screen. **Move** picks a **D-pad** or a **stick** (which also presses the D-pad, so it works in any game: **Stick as D-pad** turns that off), **Tilt** turns leaning on or off, and **Center** makes the way you hold the phone now the middle. Tilt starts by itself. Phones only allow it on secure pages, so with tilt on, the page moves to the TV's own one (`https://<TV_IP>:7980/pad`): the first time, if the browser warns that it isn't private, tap **Advanced**, then **Proceed**. On an iPhone, press any button and allow motion.
- **Up to 4 players**, one phone each: pick **Player 1** to **4**.
- **Hold several buttons** at once, and slide a thumb from one to the next.
- **Menu**, at the top, opens RetroArch's Quick Menu during a game: **Resume** to go back, **Close Content** to quit the game, **Save State** to keep your place.
- **On a computer**, the keyboard works too: arrows, **Z X A S** for the buttons, **Q W** for the shoulders, **Enter** for Start, **Shift** for Select.

**Turn it on once, in RetroArch on the TV:** Settings → Network → turn on **Network Commands** (for Menu) and **Network RetroPad**, and below it **User 1 Network RetroPad** (User 2 for a second phone, and so on). Close RetroArch and open it again, then load a game. The page says when RetroArch is listening.

- It doesn't need `remote.sh` or debugging. RetroArch reads the buttons itself, from the TV's own web page, the same way as from a controller.
- **Set a PIN** (`sh pin.sh <TV_IP> 123456`): without one, anyone on your Wi-Fi could open the page.
- **PlayStation:** most PlayStation games only read the D-pad, so the left stick also presses it (**Stick as D-pad**, a switch between the sticks). For games that use the sticks themselves, also set the game's **Quick Menu → Controls → Port 1 Controls → Device Type** to **DualShock**.
- Touch buttons can't be felt like real ones, so fast games are harder than with a real controller. Wi-Fi adds a little delay too, usually too small to notice.

</details>

<details>
<summary><b>Can I call the TV from my phone?</b></summary>
<br>

Yes, one way. Open **Call** on the TV's web page (or the **Call** tile), pick **Video** or **Audio only**, and tap **Start call**. It plays on the TV straight away, over whatever is on, and nobody has to answer. **End call**, or closing the page, takes it off the TV and turns your camera and microphone off.

| Call with | On the TV |
|---|---|
| **Video** | Your camera and your voice, full screen or in a corner |
| **Audio only** | Just your voice, over whatever is on. Nothing shows on the screen. Your camera stays off. |

During the call you can switch between **Video** and **Audio only**, the **Front** or **Back** camera, and **Full screen** or **Corner**. While the call is on, the phone shows **On the TV · it hears you** when your voice is reaching the TV.

**Like an intercom:** with **Audio only**, pick **Hold to talk** (the default) or **Always on**. With Hold to talk, the call stays open and the TV only hears you while you hold the big button, so you can speak whenever you need to.

**First time:**

1. The page explains a one-off step: browsers only let a page use the camera and microphone over a secure (https) connection, so calls open on the TV's secure address, `https://<TV_IP>:7980/call`. Tap **Continue**.
2. Your browser warns that the connection isn't private, because the TV made its own certificate. Tap **Advanced**, then **Proceed** (on iPhone: **Show details**, then **visit this website**).
3. Allow the camera and microphone when asked.

It only warns again if the TV's IP address changes, or once a year. Set a fixed IP for the TV in your router to avoid the first.

**Good to know:**
- **The TV can't see or hear you back.** TVs have no camera, and apps can't use the remote's microphone.
- **One call at a time.** A new call replaces the one on the TV.
- The video goes straight from the phone to the TV over your Wi-Fi, never through the internet. Calls need the PIN if you set one.
- **It doesn't interrupt what's on, but you're louder.** The show keeps playing. While you talk, the TV turns it down, the way map directions dip music, and brings it back up a moment after you stop. Your voice is also boosted. On Android 8 and newer this works with almost every app (YouTube, Netflix, Stremio…). On Android 6 and 7, each app decides: most turn down, a few pause.
- The call stays open while the call page is open. Android phones keep it going with the screen off; iPhones usually drop it when locked.

**Which TVs:** calls need **Android 6 or newer** and Android's **WebView** turned on (keep `com.google.android.webview` on in the cleanup). Tested on a Sony BRAVIA with Google TV. Most Android TVs and boxes made since about 2017 should work: Sony, Philips, TCL, Chromecast with Google TV, Nvidia Shield, Xiaomi Mi Box S and Mi Box 4. On cheaper boxes like the Mi Box or Mi TV Stick, video can be less smooth (audio only is always easy). Boxes on Android 5, like the Mi Box 3, can't take calls. Fire TV is untested.

</details>

<details>
<summary><b>Can Home Assistant control the TV?</b></summary>
<br>

Yes, once the web page is on. `GET http://<TV_IP>:7979/status` says what's open, what's playing and the volume. `POST` to `/open` (`{"app": "netflix"}`), `/home`, `/media` (`{"action": "pause"}`: play, pause, playpause, stop, next, previous) and `/volume` (`{"level": 10}`, `{"change": -2}` or `{"mute": true}`). `GET /apps` lists what can be opened. In Home Assistant:

```yaml
rest_command:
  tv_pause:
    url: http://<TV_IP>:7979/media
    method: post
    content_type: application/json
    headers:
      X-Pin: "123456"          # only if you set a PIN with pin.sh
    payload: '{"action": "pause"}'
  tv_message:
    url: http://<TV_IP>:7979/notify
    method: post
    content_type: application/json
    payload: '{"title": "{{ title }}", "message": "{{ message }}", "duration": 15, "sound": true}'
sensor:
  - platform: rest
    name: TV
    resource: http://<TV_IP>:7979/status
    headers:
      X-Pin: "123456"          # only if you set a PIN
    value_template: "{{ value_json.media.state if value_json.media is defined else 'idle' }}"
    json_attributes: [app, media, volume, screen]
```

To see what's playing, the home screen gets media and usage access over adb when the web page is turned on. `sh messages.sh <TV_IP> off` takes them away.

</details>

<details>
<summary><b>The TV's clock is wrong</b></summary>
<br>

`sh clock.sh <TV_IP>` turns on the TV's network time and sets the time zone to where your internet connection is, or one you name: `sh clock.sh <TV_IP> Europe/London`. `setup.sh` already does this.

</details>

<details>
<summary><b>Where does the avatar come from?</b></summary>
<br>

From the Google account signed in on the TV: `install.sh` reads its address over adb and the home screen shows its first letter. Android doesn't let other apps use the account's photo, so you can upload one on the Wallpapers page instead. Only the letter or photo leaves the TV, never the address. Changed accounts? Run `setup.sh` again.

</details>

<details>
<summary><b>How do I update or undo it?</b></summary>
<br>

**Update:** turn debugging back on, download the new release, and run `sh setup.sh <TV_IP>` again. Your apps, photos and settings stay.

**Undo:** `sh undo.sh <TV_IP>` turns your TV's own home screen back on and removes Telebisyon.

</details>

<details>
<summary><b>Everything else: TV cleanup, TV brands, problems</b></summary>
<br>

Telebisyon's home screen and install scripts come from TV Detox, so its help applies here too:

- [Turning off bloatware and ads](https://github.com/Ansub/tv-detox#readme), with Claude Code or Codex, or `candidates.sh` and [docs/debloat.md](docs/debloat.md)
- [Which TVs it works on](https://github.com/Ansub/tv-detox#help), and notes for Chromecast, Sony, Philips, TCL and OnePlus
- [Home opens the wrong screen, a remote button stopped working, the TV is stuck restarting](https://github.com/Ansub/tv-detox#help)

</details>

<details>
<summary><b>For developers: build it yourself</b></summary>
<br>

With Java 17 and the Android SDK installed, `setup.sh` and `install.sh` build the home screen instead of downloading it. On a Mac:

```sh
brew install openjdk@17
brew install --cask android-commandlinetools
sdkmanager "platforms;android-34" "build-tools;34.0.0"
sh build.sh                 # builds out/tvhome.apk
sh install.sh <TV_IP>       # installs your build
sh ci/smoke-test.sh <TV_IP> # checks it works
```

Default apps go in `apps.txt`. The labels follow the TV's language, with 16 languages built in; translations are in `src/com/knz/telebisyon/Strings.java`. Keep `key.jks`, made on your first build: updates must be signed with the same key. Releases are built and signed by GitHub Actions when a `v*` tag is pushed.

It's plain Java, no libraries, no Gradle, and uses about 30 MB of RAM.

</details>

## Contributing

Pull requests are welcome for fixes that keep working on every TV. Like TV Detox, this sticks to official apps and Android's own settings, so changes that add ad blockers or unofficial apps won't be merged. For the cleanup and TV-specific fixes, contribute to [TV Detox](https://github.com/Ansub/tv-detox).

## Credits

Telebisyon is built on [**TV Detox**](https://github.com/Ansub/tv-detox) by **Ansub Khan**: the home screen, the TV cleanup and the install and undo scripts are his work. Thank you.

- Watch TV Detox in action: [**Claude Made My Old Android TV Feel Brand New**](https://www.youtube.com/watch?v=fP2SGGVsaB0).
- TV Detox in the press: see [press.md](press.md).

The sample wallpapers in `wallpapers/` are from [Unsplash](https://unsplash.com), by [Geranimo](https://unsplash.com/@geraninmo), [Jonatan Pie](https://unsplash.com/@r3dmax) and [Wade Meng](https://unsplash.com/@wademm3). See [wallpapers/CREDITS.md](wallpapers/CREDITS.md) for each photo.

---

<div align="center">

**Telebisyon** by **knz**, forked from [TV Detox](https://github.com/Ansub/tv-detox) by Ansub Khan.

<sub>MIT License · see [LICENSE](LICENSE)</sub>

</div>
