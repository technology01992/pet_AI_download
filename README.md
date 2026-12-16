# PET_AI download

This repository holds the PET_AI installers only. The application source is not published here.

## Windows

[Download for Windows](https://github.com/technology01992/pet_AI_download/releases/latest/download/parakito-AI-windows.exe)

Run the file to install PET_AI. Windows SmartScreen may ask for an extra confirmation the first time, because the build is not code-signed. Click **More info**, then **Run anyway**.

## Mac

- [Download for Mac with Apple Silicon (M1 or later)](https://github.com/technology01992/pet_AI_download/releases/latest/download/parakito-AI-mac-apple-silicon.dmg)
- [Download for Mac with an Intel chip](https://github.com/technology01992/pet_AI_download/releases/latest/download/parakito-AI-mac-intel.dmg)

Open the file and drag PET_AI into Applications. The Mac app is not code-signed, so run this once in Terminal before opening it:

```
xattr -cr /Applications/PET_AI.app
```

To check which Mac you have, open the Apple menu and choose **About This Mac**. "Chip: Apple M…" means Apple Silicon. "Processor: Intel…" means Intel.
