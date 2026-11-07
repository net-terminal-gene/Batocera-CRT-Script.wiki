# Why HDMI Is Not Used for CRT Output

The CRT Script does not use HDMI as the CRT output. Use **VGA**, **DVI-I**, or **DisplayPort**.

HDMI can still work in some setups, with limits. A setup that happens to work is a different thing from official support. The script is designed and tested around the ports above.

## What the script has to output

The script has to switch to real CRT timings. That includes 256x224, 320x240, interlaced modes, unusual refresh rates, and other low-dot-clock modelines. Those timings need to come from the graphics output itself. Every emulator and every application would otherwise need its own super-resolution path.

Super resolutions can get around a low pixel clock when a program supports them and scales them correctly. They do not cover every program. The script also has to support software that must send the real low-resolution timing.

## The HDMI pixel clock

HDMI's minimum pixel clock is 25.175 MHz. That figure is the clock for the standard VGA mode, 640x480 at 60 Hz. The 15 kHz timings above sit under that floor. HDMI is a poor fit for that kind of analog CRT output, and on a PC with a supported AMD dGPU or APU it should not be the CRT output.

## Why DisplayPort is the digital port

DisplayPort does not have that pixel-clock floor, as long as the DAC is a supported one. The path this project tests is DisplayPort into a DAC from the [DAC](Digital-to-Analog-(DAC)) page. Those are the low-resolution and interlaced timings that have actually been run here.

DisplayPort is an open VESA standard, and it is royalty-free. HDMI is a licensed standard. That licensing discourages non-standard modes, including the low dot clocks and interlaced timings this setup needs. On supported AMD dGPUs and APUs, the Linux interlaced patches behave better on DisplayPort.

## If an HDMI-to-VGA DAC looks fine

An HDMI-to-VGA DAC can look right when the picture is a super resolution the whole time. Trying that on your own machine is fine. Designing the CRT Script around it, and calling it supported, is a separate decision. This project does not do that.

A DAC does not have to add scaling latency. Latency is not why HDMI is left out. The limit is which timings the port can carry, and how low the pixel clock can go.

## What to connect instead

VGA and DVI-I already output RGBHV. DisplayPort needs a [DAC](Digital-to-Analog-(DAC)) first. The short version of that chain is on the [Quick Start](Home).

HDMI is fine for a temporary HD screen while you install. It is not the port that drives the CRT.
