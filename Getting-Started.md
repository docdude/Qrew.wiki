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

### 3. Configure Audio
- Click the gear icon for Settings
- Verify VLC backend is selected
- Configure your speaker layout

### 4. Select Channels
- Choose which speaker channels to measure
- Common configurations:
  - Stereo: L, R
  - 5.1: L, R, C, LS, RS, LFE
  - 7.1.4: Add LB, RB, TFL, TFR, TBL, TBR

### 5. Start Measurement
- Click "Clear/Restart" to begin fresh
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