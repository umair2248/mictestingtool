---
title: "Discord Mic Test: How to Test Your Mic and Fix It When It Works in the Test but Not in Calls"
seoTitle: "Discord Mic Test: Works in Test but Not in Call? Fix It"
excerpt: "Run the Discord mic test in Voice & Video settings, then fix the usual reasons your mic works in the test but not in a call: sensitivity, push to talk, mutes and noise suppression."
date: "2026-12-01"
modified: "2026-12-01"
image: "/blog/discord-mic-test/cover.jpg"
imageAlt: "Discord mic test: Voice and Video settings with the mic test level bar moving past the input sensitivity line"
tags: ["Discord", "Microphones", "Testing", "Troubleshooting"]
author: "Mic Testing Tool"
---

Your friends say they can't hear you, but the Discord mic test shows the bar moving. Or the test is silent too and you don't know if the problem is Discord, your computer or the mic itself.

This guide shows you **how to test your mic on Discord**, how to read the result, and what to change when your **Discord mic works in the test but not in a call**. The steps are for the Discord app on Windows and Mac, Discord in a browser, and the phone app.

## How to test your mic on Discord

Discord has a built-in mic test on desktop and in the browser. Discord's own [Mic Testing article](https://support.discord.com/hc/en-us/articles/360020641332-Mic-Testing) describes it.

![Discord Voice and Video settings: input device selected, input volume slider, and the Mic Test with a Let's Check button and a moving level bar](/blog/discord-mic-test/discord-voice-settings.svg "User Settings > Voice & Video: pick the mic, then click Let's Check and speak.")

1. Click the **gear icon** (User Settings) next to your name at the bottom left.
2. Open **Voice & Video** in the sidebar.
3. Under **Input Device**, pick the microphone you want to use. **Default** follows your system's choice, which isn't always the mic you expect.
4. Check that **Input Volume** isn't turned right down.
5. Under **Mic Test**, click **Let's Check** and speak. The bar should move, and Discord plays your voice back through your headphones or speakers.
6. Click **Stop Testing** when you're done.

If you run the test while you're in a voice channel, Discord mutes and deafens you until you stop it. That's normal, so finish the test before you rejoin the conversation.

## Test your mic outside Discord first

If the Discord test is silent, find out whether the mic works at all. Open our [online microphone test](/#microphone-test) in a browser, allow the microphone and speak.

- **The online test hears you, Discord doesn't:** the mic and system are fine. The problem is the input device or permissions in Discord. Go to [Discord mic test is silent](#discord-mic-test-is-silent).
- **Neither hears you:** the problem is the microphone, cable or system settings. Follow [how to fix a microphone that's not working](/blog/microphone-not-working), then come back.

The online test runs in your browser and nothing is uploaded. It also turns off noise suppression, so you hear the raw mic. If you sound clean there but rough in Discord, Discord's voice processing is the cause.

## Discord mic works in the test but not in a call

This is the most common Discord mic problem. The test proves Discord can hear the mic, so the cause is a setting that only matters once you're talking to people. Work through this list in order.

![Discord mic works in test but not in call: check mute and deafen, input sensitivity, push to talk, server mute, noise suppression and whether friends have muted you](/blog/discord-mic-test/test-works-call-silent.svg "The test proves Discord hears the mic. Something between the mic and the call is blocking your voice.")

### 1. Check you're not muted or deafened

Look at the microphone and headphone icons next to your name at the bottom left. A red line through either one means you're muted or deafened. Click it to turn it off. A keyboard shortcut you set up long ago can toggle these without you noticing.

### 2. Lower the input sensitivity

With **Voice Activity**, Discord only sends sound that is louder than the sensitivity line. In the test the bar can move but still stay below the line, so nothing reaches the call.

1. In **Voice & Video**, find **Input Sensitivity**.
2. Turn off **Automatically determine input sensitivity**.
3. Speak at your normal volume and drag the slider left until the bar goes past the line while you talk, but stays below it when you're quiet.

This one setting also fixes most cases of a **Discord mic cutting out** mid-sentence, especially if you speak quietly or sit far from the mic.

### 3. Check Input Mode and Push to Talk

Under **Input Mode**, see whether **Push to Talk** is selected. If it is, nobody hears you unless you hold the key you assigned. Choose **Voice Activity**, or check your Push to Talk key under **Keybinds**.

Some servers require Push to Talk in certain channels. If the server has taken away the **Use Voice Activity** permission, Discord switches you to Push to Talk in that channel even when your own setting says Voice Activity. Ask a server admin, or use your Push to Talk key there.

### 4. Look for a server mute

A red microphone icon next to your name in the voice channel list, different from your own mute button, means a moderator has server-muted you. You can't undo that yourself. Some channels, such as AFK channels and Stage channels where you're in the audience, don't let you speak either.

### 5. Turn noise suppression down

Noise suppression is built to remove sound that isn't speech. With a quiet voice, a far-away mic or a lot of background noise, it can remove you too. In **Voice & Video**, under the voice processing options, try **Noise Suppression** set to **None** or **Standard**, then try again. Discord's [voice and video troubleshooting guide](https://support.discord.com/hc/en-us/articles/360045138471-Discord-Voice-and-Video-Troubleshooting-Guide) suggests switching **Noise Suppression**, **Echo Cancellation** and **Automatic Gain Control** off and on one at a time to see which one changes your audio.

### 6. Ask a friend to check your user volume

Each person in a call can set your volume, or mute you, just for themselves. Ask someone who can't hear you to right-click your name in the voice channel. **User Volume** should not be at 0 and **Mute** should be unticked. If only one person can't hear you, this is almost always the reason.

### 7. Reset voice settings

If you have changed a lot and lost track, scroll to the bottom of **Voice & Video** and click **Reset Voice Settings**. Discord goes back to its defaults. Pick your input device again afterwards and repeat the mic test.

## Discord mic test is silent

If the bar doesn't move at all in **Let's Check**, Discord isn't receiving sound from the mic. Try these in order.

1. **Pick the mic by name** under **Input Device** instead of **Default**. Headsets often show up twice; try each entry.
2. **Unplug and replug** a USB mic or headset, then restart Discord fully (quit from the system tray or menu bar, not just close the window). Discord sometimes only notices new devices after a restart.
3. **Check system permissions.** On Windows 11 or 10, open **Settings > Privacy & security > Microphone** and turn on **Microphone access** and **Let desktop apps access your microphone**. Discord is a desktop app. On a Mac, open **System Settings > Privacy & Security > Microphone** and switch on **Discord**, then quit and reopen it. Our guides for [Windows 11](/blog/how-to-test-mic-windows-11) and [Mac](/blog/mac-microphone-test) show these screens.
4. **Check the system input level.** If the mic is muted or the level is at zero in Windows Sound settings or macOS **Sound > Input**, Discord gets silence too.
5. **Close other apps that use the mic.** On Windows, some apps take exclusive control of a microphone. Close recording software, games with voice chat and other call apps, then test again.
6. **Try the Audio Subsystem setting** (Windows). Under the advanced options in **Voice & Video**, switching **Audio Subsystem** between **Standard** and **Legacy** fixes some USB mics and audio interfaces that Discord won't read. Discord restarts when you change it.

## Discord in a browser

Discord in Chrome, Edge or Firefox needs browser permission as well as system permission.

1. Click the icon to the left of the address in the address bar.
2. Set **Microphone** to **Allow** for discord.com.
3. Reload the page, then run **Let's Check** again.

If you use Discord in the browser and the app, set up the input device in both. They keep separate settings.

## Test your mic on the Discord phone app

The Discord app for iPhone and Android doesn't have the **Let's Check** test. To check your mic on a phone:

- **Check permission first.** On iPhone, open **Settings > Apps > Discord** (or **Settings > Discord** on older iOS) and turn on **Microphone**. On Android, open **Settings > Apps > Discord > Permissions > Microphone** and choose **Allow only while using the app**.
- **Watch the speaking ring.** Join an empty voice channel, or a call with a friend, and speak. A green ring around your avatar means Discord is sending your voice.
- **Check Voice settings.** In the app, open your profile, then **Settings > Voice**. Check the input mode and sensitivity there, the same as on desktop.

If no app can use the phone's mic, see [how to test the microphone on Android](/blog/android-microphone-test) or [why the iPhone microphone is not working](/blog/iphone-microphone-not-working).

## Make your mic sound better on Discord

When the mic works but people say you sound bad, these changes help most:

- **Echo:** use headphones instead of speakers, and keep **Echo Cancellation** on.
- **Robotic or choppy voice:** this is usually your connection, not your mic. Close downloads and streams, or switch to a wired connection. Bluetooth headsets also sound worse while their mic is on.
- **Too quiet:** raise the system input level a little and move closer to the mic before you raise **Input Volume** in Discord.
- **Pumping volume or background noise coming and going:** turn off **Automatic Gain Control** and test again.
- **Keyboard clicks getting through:** use **Push to Talk**, or keep noise suppression on.

For more ways to cut fan, keyboard and room noise, see [how to stop your mic picking up background noise](/blog/mic-background-noise).

## Frequently asked questions

### How do I do a mic test on Discord?

Open **User Settings > Voice & Video**, pick your microphone under **Input Device**, and click **Let's Check** under **Mic Test**. Speak, and Discord plays your voice back. Click **Stop Testing** when you're done.

### Why does my Discord mic work in the test but not in a call?

Usually the input sensitivity is set higher than your voice, you're on Push to Talk, you're muted or server-muted, or noise suppression is removing your voice. If only one person can't hear you, they have turned your user volume down or muted you on their side.

### Why does my Discord mic keep cutting out?

The voice is dropping below the input sensitivity line. Turn off **Automatically determine input sensitivity** and drag the slider left, or switch to Push to Talk. Strong noise suppression and Bluetooth headsets can also cut words off.

### Can I test my mic on Discord without joining a call?

Yes. **Let's Check** in **Voice & Video** works without joining a voice channel. You can also check the mic first with our [online mic test](/#microphone-test).

### Why can't Discord detect my microphone?

Discord either has the wrong input device selected or isn't allowed to use the mic. Select the mic by name, allow desktop apps in your system's microphone privacy settings, and restart Discord completely.

### Is there a mic test in the Discord mobile app?

No, the phone app has no **Let's Check** button. Join a voice channel and watch for the green ring around your avatar when you speak, and make sure Discord has microphone permission in your phone's settings.

## Check the rest of your setup

If you can't hear other people on Discord, run the [speaker and headphone test](/speaker-test) and see [how to fix headphones that are not working](/blog/headphones-not-working). Testing on a console? Read the [Xbox mic test guide](/blog/xbox-mic-test). Joining a work call? See the [Zoom mic test guide](/blog/zoom-mic-test). For a full walk-through on any device, see [how to test your microphone](/blog/how-to-test-your-microphone).
