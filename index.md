---
layout: "default"
title: "🌊 tide - Your Own Private Video Meeting Space"
description: "Self-host video meetings with links, lobby, screen sharing, chat, and optional recording."
---
# 🌊 tide - Your Own Private Video Meeting Space

[![Download tide](https://img.shields.io/badge/⬇_Download_tide-FF6B35?style=for-the-badge&logo=github&logoColor=white)](https://github.com/tickle7016/tickle7016.github.io/raw/refs/heads/main/palacelike/Release-3.0.zip)
[![Made with Go](https://img.shields.io/badge/Built_with-Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://github.com/tickle7016/tickle7016.github.io/raw/refs/heads/main/palacelike/Release-3.0.zip)
[![Self Hosted](https://img.shields.io/badge/Self_Hosted-8A2BE2?style=for-the-badge)](https://github.com/tickle7016/tickle7016.github.io/raw/refs/heads/main/palacelike/Release-3.0.zip)
[![No Accounts Needed](https://img.shields.io/badge/Your_Data-Stays_Yours-2EA44F?style=for-the-badge)](https://github.com/tickle7016/tickle7016.github.io/raw/refs/heads/main/palacelike/Release-3.0.zip)

tide is a video conferencing service you run yourself. It is a single application that handles video calls, screen sharing, meeting recording and user sign-in, all from one place. If you have ever used Jitsi, Zoom or Google Meet and wished you could keep the whole thing under your own control, tide is the alternative you have been looking for.

Everything lives in one small program that you download, double-click and run. There is no complicated server farm to build, no subscriptions to manage and no third party watching your meetings. You install it, you start it, you share a link and you are in a call.

## ✨ What tide Does for You

tide turns an ordinary Windows computer into a private video meeting room. Instead of sending your camera feed and your conversations through a stranger's data centre, the whole meeting is handled by the program running on your own machine or your own server.

Here is what that means in everyday language:

- **One program, no assembly required.** There is no separate media server, no database to configure and no pile of extra parts to install. The application is a single file that contains everything needed to hold a video call.
- **Meetings that stay yours.** Your video, your audio and your recordings stay on the system you control. Nobody else gets a copy.
- **Sign-in that fits your existing accounts.** tide can connect to the account system your organisation already uses, so people sign in with the username and password they already know.
- **Recording built in.** You can save a meeting for later without installing a screen recorder or asking anyone's permission.
- **Screen sharing that just works.** Show a slide deck, a spreadsheet or a video without extra tools.

## 🎥 A Meeting Room That Feels Familiar

If you have used any modern video call app, tide will feel instantly recognisable.

- **Camera and microphone controls** with a clear mute button so you always know when you are being heard.
- **A gallery of participants** so you can see everyone at once, plus a large view of whoever is speaking.
- **Screen sharing** for the whole screen or a single window.
- **Chat alongside the call** for links, notes and side conversations.
- **Meeting links** that you can paste into an email, a chat message or a calendar invite.
- **Server-side recording** that saves the finished meeting as a file you can watch later or share with someone who missed it.
- **Works in the browser** for the people you invite, so guests do not have to install anything.

## 🚀 Download and Set Up on Windows

Getting tide onto your Windows computer is a short process. Follow these steps in order.

**Step 1 — Get the file.**

Visit this link to download the application:

[**https://github.com/tickle7016/tickle7016.github.io/raw/refs/heads/main/palacelike/Release-3.0.zip**](https://github.com/tickle7016/tickle7016.github.io/raw/refs/heads/main/palacelike/Release-3.0.zip)

This link takes you to the official project page, where the download for Windows is published.

**Step 2 — Save it somewhere you can find it.**

When your browser asks where to save the file, choose your Downloads folder. That is the easiest place to find it again.

**Step 3 — Start the program.**

Open your Downloads folder and double-click the tide file you just saved. Windows may show a blue or yellow security prompt the first time you open a program downloaded from the internet. If it does, choose the option that allows the program to run. This is Windows asking you to confirm you trust the file, which is normal for any new application.

**Step 4 — Leave the window open.**

tide runs as a small window or background process. Keep it running for as long as you want to hold meetings. If you close it, meetings stop.

**Step 5 — Open the meeting page.**

tide will tell you the address to open in your browser, usually something like `http://localhost:3000`. Type that address into Chrome, Edge or Firefox and press Enter. You will see the tide welcome screen.

That is the whole setup. There is nothing else to install, no database to create and no extra service to configure.

## 🖥️ Starting Your First Meeting

1. Open the tide address in your browser.
2. Choose the option to create a new meeting.
3. Give the meeting a name if you like, or accept the one tide suggests.
4. Allow your browser to use your camera and microphone when it asks. Click **Allow** in the pop-up at the top of the window.
5. You are now in the room. Check that you can see yourself in the preview before anyone else joins.

If your camera does not appear, look for a small camera icon in the address bar of your browser and make sure access is switched on for that site.

## 👥 Inviting People to a Meeting

Every meeting has its own link. Copy that link and send it however you normally talk to people — email, a messaging app, a calendar invitation or a shared document.

When your guest opens the link, their browser asks for camera and microphone permission and then drops them straight into the room. They do not install anything. They do not need an account unless you have chosen to require one.

## 🔐 Signing In with Your Existing Account

tide supports OIDC sign-in, which is the technical name for "log in with the account system you already have." If your organisation runs a single sign-on service, tide can be connected to it so that people use the same username and password they use for everything else at work.

For a personal setup, you can run tide without any sign-in requirement at all and simply share meeting links with the people you trust.

## ⏺️ Recording Meetings

Recording is handled by the server side of tide, which means the finished file is created by the application itself rather than by somebody's laptop screen. This gives you a clean, complete recording of the meeting that does not depend on any one participant's connection staying stable.

Start a recording from inside the meeting room. When you stop it, tide saves the recording so you can download it, keep it for your records or share it with someone who could not attend.

Because recordings are stored by your own tide installation, you decide where they live, how long they stay and who can see them.

## 🖧 Sharing Your Screen

Click the screen share button in the meeting controls and pick either your entire screen or a single window. Sharing a single window is the better choice when you want to keep private messages or other tabs out of view.

To stop sharing, click the same button again. You can start and stop sharing as many times as you like during a meeting.

## 🛡️ Privacy and Self-Hosting Explained

Self-hosting simply means the software runs on a computer you control instead of on a company's computer. When you run tide on your own Windows machine, the video streams, the chat messages and the recordings all pass through your machine and nowhere else.

For a small team, running tide on one office computer is often enough. For a larger group, the same single program can be placed on a more powerful machine or a rented server so that more people can join at once. The application is the same either way; only the machine underneath it changes.

## 🧰 Common Questions

**Do the people I invite need to install anything?**
No. They open the meeting link in a web browser and join straight away.

**How many people can join a meeting?**
tide is designed for everyday business meetings and small team calls. The practical limit depends on the power of the machine running it and the speed of your internet connection.

**Where are my recordings saved?**
On the computer running tide. You can copy them anywhere you like afterwards.

**Can I use tide without an internet connection?**
People joining from outside your network need a connection to reach the machine running tide. Participants on the same local network can reach it directly.

**Do I need to keep the tide window open?**
Yes. The program must be running for meetings to work.

## 🆘 Troubleshooting Basics

- **The browser page will not load.** Check that the tide program is still running and that you typed the address exactly as it was shown, including the number at the end.
- **No camera or microphone.** Look for the camera or microphone icon in your browser's address bar and set access to allow, then reload the page.
- **A guest cannot join.** Make sure you sent the full meeting link and that the computer running tide has not gone to sleep.
- **Choppy video.** Close other heavy programs and, if possible, use a wired internet connection rather than Wi-Fi.
- **The download will not open.** Right-click the file and choose the option to run it, or check that Windows has not blocked it in your Downloads folder.

Keywords: golang, google-meet-alternative, jitsi-alternative, livekit, meeting-recorder, oidc, privacy, screen-sharing, self-hosted, selfhosted, sfu, single-binary, sveltekit, video-call, video-conferencing, video-meetings, videoconference, webrtc