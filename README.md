# flipper-clean-n-go

Cleaned-up, organized, and Flipper-ready collection of files from community repos.

This project filters out everything unnecessary and keeps **only files in formats your Flipper Zero can open**, properly sorted into the correct folder structure — so you can just **copy and go**.

## What's inside

| Folder | Content |
| --- | --- |
| `badusb/` | BadUSB scripts |
| `infrared/` | Remotes for TVs, air conditioners, projectors and more |
| `nfc/` | Amiibo and other NFC tags |
| `subghz/` | Sub-GHz signals, playlists and remotes |

## What it does

- Collects files from the original repos listed in [Credits](#credits)
- Keeps only the file types used on the Flipper Zero
- Skips scripts written for other devices (Bash Bunny, WHID and so on) and duplicates in mixed BadUSB collections
- Sorts everything into the correct folder structure
- Updates automatically every week, and removes files that were deleted from the original repos

## Folder structure

```text
├─ badusb/
│  └─ external/
├─ infrared/
│  └─ external/
├─ nfc/
│  └─ external/
└─ subghz/
   ├─ external/
   ├─ playlist/
   │  └─ external/
   └─ remote/
      └─ external/
```

## Usage

1. Clone the repo, or download it with **Code → Download ZIP**:

   ```bash
   git clone https://github.com/navysuntum/flipper-clean-n-go.git
   ```

2. Copy the folders you need to your Flipper Zero SD card.
3. Flip away ⚡

Keep your own files outside the `external` folders. These folders are fully replaced on every update.

## Before you run anything

The files come from many authors and are **not tested one by one**. Some BadUSB scripts can delete data or damage a system. Read a script before you run it, and use these files only on devices you own or have permission to test.

## Why

The Flipper Zero community creates a huge amount of great content — but it’s spread across many repos and mixed with files that don’t belong directly on the device.  
**flipper-clean-n-go** exists to make it _simple_ — only the files you need, in one place, ready to use.

## Credits

All content belongs to its original authors, and their license terms apply.

- **BadUSB:** [AbeNaws/Flipper-Zero-BadUsb-Scripts](https://github.com/AbeNaws/Flipper-Zero-BadUsb-Scripts), [aleff-github/my-flipper-shits](https://github.com/aleff-github/my-flipper-shits), [atomiczsec/My-Payloads](https://github.com/atomiczsec/My-Payloads), [beigeworm/BadUSB-Files-For-FlipperZero](https://github.com/beigeworm/BadUSB-Files-For-FlipperZero), [CayleRose/FlipperZero-BadUSB-Payloads](https://github.com/CayleRose/FlipperZero-BadUSB-Payloads), [FalsePhilosopher/badusb](https://github.com/FalsePhilosopher/badusb), [FalsePhilosopher/BadUSB-Playground](https://github.com/FalsePhilosopher/BadUSB-Playground), [grugnoymeme/flipperzero-badUSB](https://github.com/grugnoymeme/flipperzero-badUSB), [hak5peaks/iOS-Payloads](https://github.com/hak5peaks/iOS-Payloads), [I-Am-Jakoby/Flipper-Zero-BadUSB](https://github.com/I-Am-Jakoby/Flipper-Zero-BadUSB), [Kavitate/FlipperZeroBadUSB](https://github.com/Kavitate/FlipperZeroBadUSB), [nocomp/Flipper_Zero_Badusb_hack5_payloads](https://github.com/nocomp/Flipper_Zero_Badusb_hack5_payloads), [ooovenenoso/BadUSB-GPT](https://github.com/ooovenenoso/BadUSB-GPT), [ooovenenoso/CounterCrowdStrike](https://github.com/ooovenenoso/CounterCrowdStrike), [UberGuidoZ/Flipper](https://github.com/UberGuidoZ/Flipper)
- **Infrared:** [evilpete/flipper_toolbox](https://github.com/evilpete/flipper_toolbox), [JuliusvHaperen/Flipper-IR](https://github.com/JuliusvHaperen/Flipper-IR), [logickworkshop/Flipper-IRDB](https://github.com/logickworkshop/Flipper-IRDB), [mojitopop/Taiwan_AC_IR_Files](https://github.com/mojitopop/Taiwan_AC_IR_Files), [UberGuidoZ/Flipper](https://github.com/UberGuidoZ/Flipper)
- **NFC:** [Gioman101/FlipperAmiibo](https://github.com/Gioman101/FlipperAmiibo), [w0lfzk1n/Flipper-Zero-NFC-Trolls](https://github.com/w0lfzk1n/Flipper-Zero-NFC-Trolls), [evilpete/flipper_toolbox](https://github.com/evilpete/flipper_toolbox), [nortakales/flipper-zero-tonies](https://github.com/nortakales/flipper-zero-tonies), [UberGuidoZ/Flipper](https://github.com/UberGuidoZ/Flipper)
- **Sub-GHz:** [amauzero/sub-cars](https://github.com/amauzero/sub-cars), [jimilinuxguy/customer-assistance-buttons-sdr](https://github.com/jimilinuxguy/customer-assistance-buttons-sdr), [evilpete/flipper_toolbox](https://github.com/evilpete/flipper_toolbox), [UberGuidoZ/Flipper](https://github.com/UberGuidoZ/Flipper)
- Cleanup & structure: [navysuntum](https://github.com/navysuntum)
