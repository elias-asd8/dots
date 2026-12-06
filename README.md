# 🚀 dots — The Ultimate Dotfile Manager

![GitHub last commit](https://img.shields.io/github/last-commit/elias-asd8/dots?color=blue&style=flat-square)
![GitHub repo size](https://img.shields.io/github/repo-size/elias-asd8/dots?color=green&style=flat-square)
![Shell Script](https://img.shields.io/badge/Language-Bash-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white)

A lightweight, automated, and highly defensive Bash script to manage, version-control, and backup your `~/.config` directory. Built for **Arch Linux / Omarchy** users who want zero-friction backups.

## Features:
- **auto whitelisting:** auto detects new configs and adds them to .gitignore with no manual editing 
- **strict mode:** uses `set -uo pipefail` to catch errors immediately and prevent silent data corruption
- **deny list:** built in regex catching private stuff and bloatware like browser cookies
- **one cmd sync:** `dots update` stages, commits and pushes ur entire setup quickly

## installation
tldr: clone and move the program to a directory in ur PATH 
PRs are highly accepted!!!

```




