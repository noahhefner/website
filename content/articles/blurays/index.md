---
title: "2026 Blu-Ray Ripping Guide"
date: 2026-12-06T16:16:13-05:00
description: "My Blu-Ray ripping workflow for 2026"
banner: "shelf.jpg"
draft: true
---

Write your article here.

## Hardware

To get started ripping Blu Ray discs, the first piece of hardware you'll need is a Blu Ray disc drive. This is buy far the most confusing part of the process, as not all drives have the same capabilities. Especially if you want to rip 4K UHD discs, pay close attention to the exact drive model, firmware version, and LibreDrive comatibility. The best resource for drive information is the [MakeMKV Forums](https://forum.makemkv.com/). 

I purchased this ASUS BC-12B1ST 12x on eBay a few years back. Unfortunately the prices for this drive on the used market have trippled since I purchased mine. It rips standard and UHD discs with no firmware flashing required.

image here

If you plan on re-encoding your ripped BluRay files (you should), you may want to pick up a graphics card to speed up the encoding process. Nvidia cards have NVENC and AMD cards have AMD VCN. I just use an old GTX 1660 TI that I've had since college.

image here

## Software

**MakeMKV**

Now for the star of the show that makes this whole process possible: [MakeMKV](https://www.makemkv.com/). MakeMKV is an easy to use tool for ripping BluRay and DVD dics "into a free and patent-unencumbered format that can be played anywhere"[1]. Crucially, MakeMKV can sidestep disc protection protocols like AACS and BD+.

MakeMKV is available for Windows, macOS, and Linux. As an Arch user (btw), I found the [Flatpak distribution](https://flathub.org/en/apps/com.makemkv.MakeMKV) the most convenient for my setup.

**Handbrake**

After ripping the data off your disc, you'll be left with a `.mkv` file. This file will be somewhere in the neighborhood of 50 gigabytes for a standard blu ray or 100 gigabytes for a UHD disc. Now you *can* just throw those files on your server and be done with it, but for the rest of u

## Resources

- [MakeMKV Forums](https://forum.makemkv.com/) - All things ripping.
- [TheDiscDB](https://thediscdb.com/) - For finding the right playlist to rip.

## Sources

1. [MakeMKV Website](https://www.makemkv.com/)