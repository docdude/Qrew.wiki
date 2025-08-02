# Getting Started with Qrew

This guide will help you get up and running with Qrew quickly.

## Prerequisites

Before using Qrew, ensure you have:

1. **VLC Media Player** installed
   - Required for audio playback
   - Download from: https://www.videolan.org/vlc/

2. **REW (Room EQ Wizard)** with API license
   - Required for measurements
   - Download from: https://www.roomeqwizard.com/
   - API license required (available with REW Pro)

3. **Audio Interface** properly configured
   - Multi-channel output capability
   - Calibrated measurement microphone

## First Run

### 1. Start REW
- Launch REW first
- Go to Preferences → API
- Enable "Allow API Access"
- Note the API port (default: 4735)

### 2. Launch Qrew
- Run the Qrew executable or `pip install qrew` and run `qrew`
- Qrew will automatically detect REW


### 3. Load Stimulus File

Before starting measurements, you need to prepare sweep files for each channel you want to measure.

#### Sweep File Nomenclature

Qrew uses a specific naming convention to automatically detect which sweep file corresponds to each speaker channel:

**Format**: `[prefix]-[description]-[CHANNEL].[extension]`

**Supported Extensions**: `.mp4`, `.mlp`, `.wav`

**Examples**:
- `sweep-log-L.mp4` (Left channel)
- `measurement-sine-R.mp4` (Right channel) 
- `test-chirp-C.mlp` (Center channel)
- `audio-sweep-LS.wav` (Left Surround)
- `my-test-signal-LFE.mp4` (Subwoofer)

#### Channel Naming Conventions

Common channel identifiers that Qrew recognizes:

| Channel | Code | Example Filename |
|---------|------|------------------|
| Left | `FL` | `sweep-FL.mp4` |
| Right | `FR` | `sweep-FR.mp4` |
| Center | `C` | `sweep-C.mp4` |
| Left Surround | `SLA` | `sweep-SLA.mp4` |
| Right Surround | `SRA` | `sweep-SRA.mp4` |
| Left Back | `SBL` | `sweep-SBL.mp4` |
| Right Back | `SBR` | `sweep-SBR.mp4` |
| LFE/Subwoofer | `LFE` or `SW1` | `sweep-LFE.mp4` |
| Top Front Left | `TFL` | `sweep-TFL.mp4` |
| Top Front Right | `TFR` | `sweep-TFR.mp4` |
| Top Rear Left | `TRL` | `sweep-TRL.mp4` |
| Top Rear Right | `TRR` | `sweep-TRR.mp4` |

#### How It Works

1. **Click "Load Stimulus File"** in Qrew
2. **Qrew automatically scans** the same directory for all sweep files
3. **Channel detection**: Uses regex pattern matching to identify the channel from the filename
4. **Validation**: Only files with recognized channel names will be available for measurement

#### Requirements

- **Channel identifier must be immediately before the file extension**
  - ✅ Good: `my-sweep-FL.mp4`
  - ✅ Good: `test-signal-SLR.mlv`
  - ❌ Bad: `L-sweep-test.mp4` (channel not at end)
  - ❌ Bad: `sweep-L-extra.mp4` (text after channel)

- **All sweep files should be in the same directory**
- **Use consistent file extensions** (`.mp4`, `.mlp`, or `.wav`)
- **Ensure you have sweep files for all channels you plan to measure**

#### Tips

- **Organize by system**: Keep sweep files for each speaker system in separate folders
- **Use descriptive prefixes**: `log-sweep-L.mp4` vs `sine-sweep-L.mp4` 
- **Check before measuring**: Verify all needed channels appear in Qrew's channel selection
- **Consistent levels**: Ensure all sweep files have the same output level

### 4. Configure Audio
- Click the gear icon for Settings
- Verify VLC backend is selected, show gui or not, can use auto(Qrew detects whats installed), libvlc backend(minimal gui/non-gui player), or subprocess(VLC app gui/non-gui player)
- Configure your speaker layout, or manually select speakers you will measure

### 4. Select Channels
- Choose which speaker channels to measure
- Common configurations:
  - Stereo: FL, FR
  - 5.1: FL, FR, C, SLA, SRA, SW1
  - 7.1.4: Add SBL, SBR, TFL, TFR, TRL, TRR

### 5. Start Measurement
- Click "Start Measurement" to begin
- Qrew will guide you through each position
- Move the microphone when prompted

## Measurement Workflow

1. **Position Dialog**: Tells you where to place the microphone
2. **Automatic Sweep**: Plays test signal through each speaker
3. **Quality Check**: Evaluates measurement quality
4. **Next Position**: Guides you to the next location

## Tips for Best Results

- Ensure room is quiet during measurements
- Use a calibrated measurement microphone
- Keep microphone cable away from speakers
- Allow speakers to warm up before measuring
- Use consistent microphone height across positions
