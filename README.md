# Periscope

Video scopes for colorists on macOS. Periscope measures the exact signal from a node in DaVinci Resolve and shows which pixels make up any part of a trace.

**[Download the latest version](https://github.com/wojtiman/periscope/releases/latest)** · [About the app](https://marcinwojciechowski.com/periscope/)

- **Linked to the picture**: point at a trace to see its pixels in the picture, or point at the picture to see where it lands on every scope
- **Scopes**: waveform, parade, vectorscope, histogram, CIE 1931, saturation/luma and density, plus levels, grey balance, shot matching and a QC log
- **Shot matching**: a still or a second Resolve node sits behind the live trace, with the differences listed in 10-bit codes
- **Signals**: 15 types, including Rec.709, P3, Rec.2020 PQ and HLG, DaVinci Intermediate, ACEScct, LogC3, LogC4 and S-Log3
- **Sources**: Resolve, image files, a display or a window, and Blackmagic SDI input (experimental)
- **Verify Accuracy…**: 16 measurements of known signals that you can run on your own Mac

## Requirements

- macOS 14 or later on a Mac with Apple silicon
- For Resolve: the Periscope Link plugin, included in the app
- For SDI: a Blackmagic device with Desktop Video

## Setup with DaVinci Resolve

1. Open the DMG and drag Periscope to Applications.
2. In Periscope, choose DaVinci Resolve as the source and click "Install Plugin…". macOS asks for an administrator password, because plugins live in a system folder.
3. Restart Resolve, put Periscope Link on the last node and set Signal to what that node outputs.

The plugin passes the picture through unchanged.

## Good to know

- SDI input hasn't been tested with a live signal yet.
- Screen capture is accurate to about 1–2 codes in 10-bit, and about 5 in deep black. Use the Resolve plugin for critical work.
- There are no audio meters, NDI or AJA support.

The app is signed and notarized by Apple. It checks this page for new versions and installs them only when you click.

DaVinci Resolve, Blackmagic Design, ARRI, Sony and other names are trademarks of their owners. Periscope isn't affiliated with them.
