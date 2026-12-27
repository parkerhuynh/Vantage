# Vantage

Control your Mac with your hands and your voice. Vantage follows your hands through the camera, moves the pointer across all your monitors, pops up holograms when you want them, and answers when you talk to it.

## Privacy

Nobody else can see your camera. Hand and face tracking happens on your Mac, and the app never saves or sends video, pictures, sound or face measurements. Only your settings are kept, along with finger proportions if you teach it your hands, a description of your voice if you teach it that, and whatever you ask Vantage to remember. All of it stays on your Mac, and you can delete them under Hands and Voice. If the app freezes, it saves a technical report of what it was doing in your Library/Logs/Vantage folder, reopens itself and tells you; the report is never sent.

The app goes online only for:

- **Updates:** when it opens and every six hours, it downloads the latest version number from GitHub, and the new app if there is one. It installs at launch, or asks first if you are already using it. Only versions signed by the developer are accepted. After an update, a banner says what changed; you can read it again under About. Turn off **Update automatically** under About to check by hand instead.
- **Asking Vantage for facts** looks the subject up on Wikipedia. Searches, and questions about news or weather, open Google in your browser. Opening a website by voice loads that website.
- **Asking for a song** searches in your own Spotify or Music app.
- **Harder questions**, if you add your own OpenRouter key and leave its switch on: the question and the conversation around it are sent to [OpenRouter](https://openrouter.ai), only for hosts that promise to keep nothing. Commands, what is on your screen and what you asked Vantage to remember are left out. The key is kept in your keychain.
- **Weather**, if you turn it on: the city you type is sent to [Open-Meteo](https://open-meteo.com).
- **The natural voice**, if you download it: two files from GitHub, once. **Teaching Vantage your voice** also downloads one or two files from GitHub, once.

Voice is off until you turn it on. Vantage then uses the microphone only after you wake it, while it answers so you can interrupt, and for a few seconds afterwards so you can go on talking; turn those off with **Let me interrupt answers** and **Keep listening after an answer**. Dictating keeps it on until you stop or are quiet for 45 seconds. If you also turn on **Hey Vantage**, the microphone stays on to listen for those words. Either way your voice is turned into text on your Mac, and only what you ask Vantage to type or write down is kept. When you ask about your screen, Vantage reads the window under the pointer on your Mac and keeps no picture.

## Install

Needs an Apple silicon Mac with macOS 14 or later.

1. Download [Vantage.dmg](https://github.com/parkerhuynh/Vantage/raw/downloads/Vantage.dmg), open it and drag Vantage to Applications.
2. The app is not registered with Apple, so macOS blocks it the first time. Open System Settings > Privacy & Security, scroll down and click **Open Anyway**.

## Talk to Vantage

A voice assistant with a British voice. It understands loose wording ("turn the volume up a bit") and several orders at once ("open Safari and scroll down"). On macOS 26 or later with Apple Intelligence it can also hold a conversation: it remembers what you both just said, so "why", "something funnier" or "a bit more" work, and it only opens a web search for things like today's news and scores. It uses the model on your Mac, so nothing you say is sent to an AI service unless you add a free [OpenRouter](https://openrouter.ai/settings/keys) key under Voice > Harder questions. Vantage then asks a bigger online model only when a question is hard, such as a problem with several steps or a detailed plan. Everything else, and anything the online model cannot answer, is handled on your Mac. A switch in the same place turns it off without removing your key. It can be wrong, and it is never allowed to type, press, close or quit anything by itself. Turn it on under Voice, then clap, press **Control-Option-V** or, if you turn it on, say "Hey Vantage", and speak.

To interrupt an answer, say "stop", "wait" or simply your next question. This does not work with Bluetooth microphones, and works best with the volume not too high.

To make Vantage ignore other people, the TV and its own speakers, choose **Teach Vantage my voice** under Voice and read three sentences. It keeps a description of your voice on your Mac, never a recording, and you can delete it there. This is a convenience, not a lock: a similar voice or a recording of you can get through. Dictation still types what anyone says.

Under Voice you can download **George**, a natural British voice (112 MB) that also runs on your Mac.

| | Say |
|---|---|
| Mouse | "click", "double click", "right click", "hold", "let go", "move left", "scroll down" |
| Buttons and links | "click Sign in" |
| Keyboard | "type hello there", "press enter", "copy", "paste", "undo", "new tab", "go back" |
| Windows and apps | "open Safari", "quit Safari", "window left", "maximize", "minimize", "close window" |
| Web | "open Google and go to my email", "go to youtube.com", "Google pizza near me", "who is Ada Lovelace" |
| Reading | select some text, then "read this" |
| Mac | "volume 50", "mute", "pause", "next song", "what time is it", "how's my battery", "what's next" |
| Your screen | point at a window, then "what does this say", "summarize this page" (needs Screen Recording permission) |
| Songs | "play Yellow by Coldplay", "press play on Yellow", "play some Drake", "play my workout playlist", "what's playing" |
| Weather | "what's the weather" |
| Timers | "set a timer for 10 minutes", "remind me to stretch in 20 minutes", "cancel timer" (they end if you quit Vantage) |
| Remembering | "remember that my partner is Sam", "who is my partner", "what do you remember", "forget my partner" |
| Teaching | "when I say movie time, open Netflix and volume 40", then just "movie time" |
| Correcting | "no, I meant ..." right after a mistake; Vantage does that from then on |
| Bigger things | "command center", "keyboard", "start dictating", "transcribe this" |
| Debate | "start the rebuttal", "time a 6 minute speech", "start aff prep", "stop the clock" |
| Drawing | "start drawing", "stop drawing", "clear the drawing" |
| Vantage | "pop up", "hide everything", "what am I holding", "mouse off" |

## Pop-ups

Press **Control-Option-H** or say "pop up". A hand gesture can do it too: choose one under Hands. What you chose appears on the monitor you are pointing at and leaves again after 15 seconds, or whenever you set. Drag a pop-up anywhere, on any monitor, and it opens there next time. Close it with its ×. Touching one keeps it open.

- **Time, battery and system**, and your next calendar event if you allow it.
- **3D hologram:** pinch and move to spin it, scroll to zoom, or open your own 3D file.
- **Music visualizer:** needs macOS 14.2 and permission to hear the Mac's sound, never the microphone. Pinch the ring and turn it to change the volume.
- **Weather** for the city you type.
- **Now playing** in Music or Spotify, with buttons. It learns the song when the next one starts; browsers do not say what they play.
- **Notifications:** cards for finished timers, a low battery and calendar events about to start. Pinch one to act on it. macOS does not let apps read each other's notifications, so messages and mail do not appear.

**Hologram hands**, a separate switch under Hands, draws your hands over every app with a fingertip on the pointer.

## Songs

Vantage uses Spotify if you have it, otherwise Music; choose under Voice. For a new song it opens Spotify for a few seconds, searches there and plays the first result. It remembers which track that was and starts it directly the next time, after macOS asks once whether Vantage may control Spotify. In Music it plays from your library.

## Email

"Go to my email" opens Gmail in your browser. To use your Mac's mail app instead, change **Open my email in** under Voice.

## Command center

**Control-Option-C** or "command center" fills a monitor with panels: system, today, weather, music, debate and apps. Grab a panel by its top line or any empty part, throw it, and resize it by its corner or by pinching with both hands. The bar at the bottom shows and hides panels; **Tidy up** puts them back. A gesture can open it too: choose one under Hands.

## Type in the air

**Control-Option-K** or "keyboard" opens a big keyboard that types into the app you are using. Pinch the microphone, or say "start dictating", and talk. While dictating, say "new line", "scratch that" or "stop dictating". "Transcribe this" does the same, and if you are not in a text box it starts a new note in your Documents folder. It never dictates into password boxes. It can open by itself when you pinch a text box: turn that on under Pop-ups.

## Debate timer

**Control-Option-T** opens a speech clock with prep time for both sides. Pinch a number for the length and the clock to start or pause. It turns orange for the last 30 seconds, chimes at zero and then counts how far over you are. It stays open until you close it. Set the prep time under Pop-ups.

## Draw on your screen

**Control-Option-D** or "start drawing". Pinch and move to draw in neon over any app. A thumb and middle finger pinch undoes a line. **Keep** leaves the drawing up while you work; the × erases it.

## Name what you hold up

Turn on **Name things I hold up**, or ask Vantage "what am I holding?". Recognition runs on your Mac, knows about a thousand everyday things and is sometimes wrong. Pinch the card to hear about the object; that sends its name, never a picture, to Wikipedia.

## Several monitors

The pointer moves across all monitors the way macOS has them arranged, with longer strides on bigger ones. On an ultrawide, pop-ups stay near the middle. Under **Displays**, **Set up my reach** learns how far your hand comfortably moves for each monitor.

## First start

Allow the camera when asked. The first time you start hand control, Vantage needs permission to control your Mac: System Settings > Privacy & Security > **System & App Protection Override** (called **Accessibility** before macOS 27.3). Turn on Vantage there, or add it with +, then try again.

## Gestures

| Gesture | Default |
|---|---|
| Point and move your finger or hand | Move the pointer, like a trackpad in the air: slow is precise, fast goes far |
| Make a fist | Hold the pointer still while you move your hand somewhere comfortable |
| Quick thumb + index pinch | Left click (twice for double-click) |
| Bend your index finger twice, quickly | Double-click |
| Hold that pinch and move | Drag |
| Thumb + middle pinch | Right-click |
| Index and middle fingers up, others folded | Scroll by moving your hand up or down |
| Pinch with both hands, then move them apart or together | Zoom in or out |
| Clap | Talk to Vantage if voice is on, otherwise open an app you choose under Hands |
| Spread your fingers wide and hold still for a second | Nothing until you choose something |
| Swipe an open hand quickly across the view | Minimize the front window |

Change these under **Hands**. For the best control, press **Teach Vantage my hands** first: in about half a minute it learns your own pinch, and what your resting hand looks like so it stops reacting to it. If clicks are still missed, use **Set up my pinch** there, or **Practice for 30 seconds**: a quick game that adjusts clicking and pointer speed to your hand. **Pointer speed** sets how far the pointer goes for the same movement. **Control-Option-M** turns mouse control on or off from any app.

## Credits

The optional voice is [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) (Apache 2.0), run by [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) (Apache 2.0). Voice matching uses [WeSpeaker](https://github.com/wenet-e2e/wespeaker) ResNet34, trained on VoxCeleb (CC BY 4.0). Weather data by [Open-Meteo](https://open-meteo.com) (CC BY 4.0).
