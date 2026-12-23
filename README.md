# flipper-clean-n-go

Cleaned-up, organized, and Flipper-ready collection of files from [UberGuidoZ/Flipper](https://github.com/UberGuidoZ/Flipper) and other community repos.

This project filters out everything unnecessary and keeps **only files in formats your Flipper Zero can open**, properly sorted into the correct folder structure — so you can just **copy and go**.

## What's inside

| Folder | Content |
| --- | --- |
| `badusb/` | BadUSB scripts |
| `infrared/` | Remotes for TVs, air conditioners, projectors and more, including the full [Flipper-IRDB](https://github.com/logickworkshop/Flipper-IRDB) |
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

The [UberGuidoZ/Flipper](https://github.com/UberGuidoZ/Flipper) repository is an amazing playground full of experiments, tools, and community creations — but it’s also huge and full of content that doesn’t always belong directly on the device.  
**flipper-clean-n-go** exists to make it _simple_ — only the files you need, from several repos in one place, ready to use.

## Credits

All content belongs to its original authors, and their license terms apply.

- **Main source:** [UberGuidoZ/Flipper](https://github.com/UberGuidoZ/Flipper)
- **BadUSB:** [AbeNaws/Flipper-Zero-BadUsb-Scripts](https://github.com/AbeNaws/Flipper-Zero-BadUsb-Scripts), [aleff-github/my-flipper-shits](https://github.com/aleff-github/my-flipper-shits), [atomiczsec/My-Payloads](https://github.com/atomiczsec/My-Payloads), [FalsePhilosopher/badusb](https://github.com/FalsePhilosopher/badusb), [FalsePhilosopher/BadUSB-Playground](https://github.com/FalsePhilosopher/BadUSB-Playground), [grugnoymeme/flipperzero-badUSB](https://github.com/grugnoymeme/flipperzero-badUSB), [hak5peaks/iOS-Payloads](https://github.com/hak5peaks/iOS-Payloads), [I-Am-Jakoby/Flipper-Zero-BadUSB](https://github.com/I-Am-Jakoby/Flipper-Zero-BadUSB), [Kavitate/FlipperZeroBadUSB](https://github.com/Kavitate/FlipperZeroBadUSB), [nocomp/Flipper_Zero_Badusb_hack5_payloads](https://github.com/nocomp/Flipper_Zero_Badusb_hack5_payloads), [ooovenenoso/BadUSB-GPT](https://github.com/ooovenenoso/BadUSB-GPT), [ooovenenoso/CounterCrowdStrike](https://github.com/ooovenenoso/CounterCrowdStrike)
- **Infrared:** [logickworkshop/Flipper-IRDB](https://github.com/logickworkshop/Flipper-IRDB), [evilpete/flipper_toolbox](https://github.com/evilpete/flipper_toolbox)
- **NFC:** [Gioman101/FlipperAmiibo](https://github.com/Gioman101/FlipperAmiibo), [w0lfzk1n/Flipper-Zero-NFC-Trolls](https://github.com/w0lfzk1n/Flipper-Zero-NFC-Trolls), [evilpete/flipper_toolbox](https://github.com/evilpete/flipper_toolbox)
- **Sub-GHz:** [jimilinuxguy/customer-assistance-buttons-sdr](https://github.com/jimilinuxguy/customer-assistance-buttons-sdr), [evilpete/flipper_toolbox](https://github.com/evilpete/flipper_toolbox)
- Cleanup & structure: [navysuntum](https://github.com/navysuntum)
