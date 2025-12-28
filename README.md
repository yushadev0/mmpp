# Minecraft MIDI & Pixelart Painter

This repository contains the source code and scripts for the **Minecraft MIDI & Pixelart Painter** project.

The project is a Python-based application that allows you to generate
music playback and pixel art inside a Minecraft world using RCON
(Remote Console) protocol. It was developed as an experimental
automation and creative tool combining MIDI playback and graphical
data for Minecraft environments. :contentReference[oaicite:1]{index=1}

## Project Summary

The application consists of two main parts:

- **Music module** that reads MIDI-like data and plays music within the Minecraft world by controlling blocks via RCON.
- **Pixel art module** that draws pixel art by placing Minecraft blocks in defined coordinates based on pixel data. :contentReference[oaicite:2]{index=2}

To work with this project, you need a running Minecraft server that
supports RCON (Spigot or Bukkit). Once the server is reachable with
RCON credentials, the scripts can send commands to play music or build
art inside Minecraft. :contentReference[oaicite:3]{index=3}

## Dependencies

This project relies on external Python libraries.

Required packages should be listed in a `requirements.txt` file.
You can install them using:

```bash
pip install -r requirements.txt
