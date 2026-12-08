---
title: "How to Stop Your Mic Picking Up Background Noise (Windows, Mac and Call Apps)"
seoTitle: "How to Stop Your Mic Picking Up Background Noise"
excerpt: "How to make your mic not pick up background noise: test it, lower the gain, move closer and turn on noise suppression in Windows, Mac and call apps."
date: "2026-12-03"
modified: "2026-12-03"
image: "/blog/mic-background-noise/cover.jpg"
imageAlt: "Stop your mic picking up background noise: a microphone level meter with room noise below a threshold line and the voice above it"
tags: ["Microphones", "Audio", "Troubleshooting"]
author: "Mic Testing Tool"
---

People on your calls hear the fan, the traffic outside, your keyboard or the TV in the next room. Your voice is there, but so is everything else.

This guide shows you **how to make your mic not pick up background noise**. First you test how much noise the mic is actually picking up, then you fix it in the order that works best: mic position and gain, noise suppression in Windows, macOS and your call app, and finally the room itself. If you hear a steady hum, buzz or hiss instead of room sounds, skip to [hum, buzz or hiss](#hum-buzz-or-hiss-that-is-not-the-room).

## Test your mic for background noise first

Before you change anything, hear what the mic hears.

1. Open our [online microphone test](/#microphone-test) and allow the microphone.
2. Stay silent for five seconds and watch the level. Then speak at your normal volume.
3. Record a short clip and play it back with headphones.

The test turns off the browser's noise suppression, echo cancellation and automatic gain, so you hear the raw mic. That makes it a fair "before" check. Note two things:

- **The level when you're silent.** If the meter moves a lot while nobody is talking, the mic is picking up the room.
- **The gap between silence and speech.** Your voice should be far louder than the background. A small gap is the real problem, not the noise on its own.

To measure how loud the room is, use the [noise meter](/noise-meter). Run it with your fan, PC and window as they normally are, then switch things off one at a time to find the loudest source.

## Why your mic picks up background noise

A microphone can't tell your voice from other sounds. It records everything that reaches it. Background noise becomes a problem when:

- **The gain is too high.** High input volume or a boost setting makes the mic sensitive enough to hear the whole room.
- **The mic is too far from your mouth.** Every time you double the distance, your voice gets much quieter but the room stays the same. You then turn the gain up, and the noise comes up with it.
- **The mic picks up sound from every direction.** Laptop mics, webcam mics and many cheap USB mics are built to hear the whole room.
- **Nothing filters the noise.** Noise suppression is off, or set too low, in Windows, macOS or the app you use.

The fixes below follow that list. Start at the top, because getting the mic closer and the gain lower helps more than any filter.

![How to stop your mic picking up background noise: move the mic closer, lower the gain and boost, turn on noise suppression, use a noise gate or push to talk, aim the mic away from noise, and treat the room](/blog/mic-background-noise/noise-fix-order.svg "Fix the mic position and gain first. Filters work much better on a clean signal.")

## 1. Move the mic closer and lower the gain

This is the single biggest fix. Bring the mic close to your mouth, then turn the input level down until your voice is clear and the room is quiet.

- **Headset mic:** bend the boom so it sits about two finger-widths from the corner of your mouth.
- **Desk mic:** place it 10 to 20 cm (4 to 8 inches) from your mouth, a little to the side so your breath doesn't hit it directly.
- **Laptop or webcam mic:** sit closer to the screen, or use a headset for calls in noisy places.

Then lower the gain.

### On Windows 11 and 10

1. Open **Settings > System > Sound**.
2. Under **Input**, select your microphone and lower **Input volume** (Windows 11) or **Volume** under device properties (Windows 10).
3. For **Microphone Boost**, open **More sound settings** (or **Sound Control Panel**), go to the **Recording** tab, double-click your mic and open **Levels**. Set **Microphone Boost** to **0 dB** or **+10 dB**. Boost adds a lot of noise and is often the main cause.

Microsoft's guide to [setting up and testing microphones in Windows](https://support.microsoft.com/en-us/windows/hardware/drivers/how-to-set-up-and-test-microphones-in-windows) shows these screens. Our [Windows 11 mic test guide](/blog/how-to-test-mic-windows-11) covers them step by step.

### On a Mac

Open **System Settings > Sound > Input**, select the mic and drag **Input volume** down until the level only moves when you speak. Apple's guide to [changing sound input settings on Mac](https://support.apple.com/guide/mac-help/change-the-sound-input-settings-mchlp2567/mac) explains the options. Older macOS versions have a **Use ambient noise reduction** box on this screen for the built-in mic; tick it if you see it.

Run the [mic test](/#microphone-test) again after each change. The silent level should drop, while your voice stays clear.

## 2. Turn on noise suppression

Once the mic is close and the gain is sensible, noise suppression removes most of what's left: fans, air conditioning, traffic and typing.

### Windows

On Windows 11, open **Settings > System > Sound**, select your microphone and look at **Audio enhancements**. Depending on your PC and its audio drivers, you may see **Voice Clarity**, **Windows Studio Effects** with **Voice Focus**, or a noise suppression option from the maker of the PC or headset (for example in the Realtek, Dell, Lenovo or HP audio app). Turn it on and test again.

If you don't see any of these, use the noise suppression in your call app instead. It works the same on every PC.

### Mac, iPhone and iPad

While you're on a call, open **Control Center** and choose **Mic Mode > Voice Isolation**. It keeps your voice and cuts the sounds around you. It works in FaceTime and many other call apps, and on recent versions also in normal phone calls on iPhone.

If people then say you sound clipped or cut off, switch back to **Standard**. See [how to test the mic on a Mac](/blog/mac-microphone-test) for more on Mic Mode.

### Android

On Samsung phones, swipe down during a WhatsApp or other app call and set **Mic mode** to **Voice focus**. Pixel phones have **Clear Calling** under **Settings > Sound & vibration** for normal calls. Other phones vary; look for noise reduction in the call screen or sound settings.

### In call and recording apps

Most call apps have their own noise filter, and it often does a better job than the system one:

- **Zoom:** **Settings > Audio**. Under **Audio profile**, choose **Zoom background noise removal**, then set **Background noise suppression** to **High** if your room is noisy.
- **Microsoft Teams:** **Settings > Devices** (or **Audio settings** in new Teams). Set **Noise suppression** to **High**. See our [Teams mic and camera test](/blog/microsoft-teams-mic-camera-test) for where these settings are.
- **Discord:** **User Settings > Voice & Video**. Set **Noise Suppression** to **Krisp** and keep **Echo Cancellation** on. Discord's [voice troubleshooting guide](https://support.discord.com/hc/en-us/articles/360045138471-Discord-Voice-and-Video-Troubleshooting-Guide) describes these options. The [Discord mic test guide](/blog/discord-mic-test) shows how to check the result.
- **Google Meet:** open **Settings > Audio** and turn on **Noise cancellation**, where your account offers it.
- **OBS Studio:** right-click your mic in the **Audio Mixer**, choose **Filters**, and add a **Noise Suppression** filter (RNNoise works well for voice).

Use noise suppression in **one** place only. Running Voice Isolation, Windows noise suppression and Krisp at the same time can make your voice sound robotic or underwater.

## 3. Use a noise gate or push to talk

Noise suppression cleans up noise while you talk. A noise gate or push to talk keeps the mic silent when you don't.

- **Discord:** turn off **Automatically determine input sensitivity** and drag the slider so the line sits just above your room noise and below your voice. Or switch **Input Mode** to **Push to Talk**.
- **OBS Studio:** add a **Noise Gate** filter. Set the close threshold just above the room noise level and the open threshold a little below your speaking level.
- **Games and other chat apps:** look for **Push to Talk** or **Voice activation threshold** in the voice chat settings.

Be careful not to set a gate too high. If it cuts the start or end of your words, lower the threshold. The [noise meter](/noise-meter) helps you see where your room noise sits.

## 4. Aim the mic away from the noise

Many headset and desk mics are **directional**: they hear best from the front and less from the back. Point the front of the mic at your mouth and the back at the noise: the PC, the window, the door.

- On a desk mic, check which side is the front. Side-address mics are spoken into from the side, not the top.
- Switch a USB mic with pattern settings to **cardioid**, not **omni** or **stereo**, for a single voice.
- Put the mic on a stand or arm instead of the desk, so it doesn't pick up typing and bumps. A foam windscreen helps with breath and fan noise.

If you're choosing a new mic for a noisy room, a headset or a **dynamic** mic held close picks up much less room sound than a sensitive condenser mic across the desk.

## 5. Make the room quieter

A few small changes go a long way:

- Turn off or move fans, heaters and air purifiers, or point them away from the mic.
- Close windows and doors.
- Move the PC under the desk, or away from the mic, and check that its fans aren't clogged with dust.
- Use a quieter keyboard, or a desk mat to cut typing noise.
- Soft things absorb echo: curtains, a rug, a sofa, a bookshelf. A small room with bare walls makes every sound bounce back into the mic.
- Turn off TV and speaker sound near you, and use headphones on calls so the mic doesn't pick up the other people.

## Hum, buzz or hiss that is not the room

If you hear a steady sound even in a silent room, the noise is coming from the mic, cable or computer, not your surroundings. Noise suppression may hide it, but it's better to fix the cause.

- **Hiss:** usually gain or **Microphone Boost** set too high. Lower them and move closer, as in [step 1](#1-move-the-mic-closer-and-lower-the-gain).
- **Hum or buzz:** often a loose or damaged cable, a 3.5 mm plug not fully in, or interference from a charger. Try another cable or port, unplug the laptop charger for a moment and listen, and move the mic cable away from power cables.
- **Clicks, whine or crackle that follows what the PC is doing:** try a different USB port, ideally on the back of a desktop PC, or a USB mic instead of the front-panel jack.
- **Bluetooth headsets:** they sound noisier and more compressed while the mic is on. Use a wired mic for anything important.

If none of that helps, see [how to fix a microphone that's not working](/blog/microphone-not-working) and our guide to [setting up a microphone](/blog/how-to-connect-set-up-microphone).

## Check the result

Go back to the [online mic test](/#microphone-test) and repeat the "before" check. The level should barely move when you're silent, and your voice should be clearly louder. Then test in the app you really use, because its own noise suppression only works there: Discord's **Let's Check**, a Teams test call or Zoom's **Test Mic** (see our [Zoom mic test guide](/blog/zoom-mic-test)).

## Frequently asked questions

### How do I make my mic not pick up background noise?

Move the mic closer to your mouth and lower the input volume and Microphone Boost. Then turn on noise suppression in your call app, or Voice Isolation on a Mac or iPhone, and point the mic away from fans and keyboards.

### How can I test my mic for background noise?

Open the [online mic test](/#microphone-test), stay silent for a few seconds and watch the level, then record a clip and play it back with headphones. Our test hears the raw mic, so you hear exactly what it picks up.

### Why does my mic pick up my keyboard?

Keys are loud and close to the mic, especially on laptops and desk mics. Move the mic off the desk onto a stand or arm, point it away from the keyboard, and use noise suppression or push to talk.

### Does Microphone Boost cause background noise?

Yes. Boost raises everything the mic hears, including the room and the mic's own hiss. Set it to 0 dB or +10 dB and raise the input volume a little instead, or move closer to the mic.

### Is noise suppression bad for my voice?

At high settings it can make your voice sound thin, robotic or cut off quiet words. Use it in only one place, and lower it if people say you're breaking up.

### Why does my mic pick up sound from my headphones or speakers?

That's echo. Your mic hears what your speakers play. Use headphones and keep **Echo Cancellation** on in your call app. If you hear sound leaking out of headphones, lower their volume.

## Check the rest of your setup

Once the mic is quiet, check that you can hear others clearly with the [speaker and headphone test](/speaker-test). Using a Blue Yeti? Our [Blue Yeti mic test](/blog/blue-yeti-mic-test) covers the best pattern and gain for one voice. For a full walk-through on any device, see [how to test your microphone](/blog/how-to-test-your-microphone).
