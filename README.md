I work on GPU upscaling performance for AMD graphics cards, and before that on wireless camera gear and ESP32 home automation.

## Projects

- **[fsr4-shader-performance-overrides](https://github.com/zgauthier2000/fsr4-shader-performance-overrides)**: faster FSR 4 upscaling on Radeon RX 6000 and RX 7000 cards, on Windows and Linux. The exact builds keep AMD's picture byte for byte.
- **[cybocap](https://github.com/zgauthier2000/cybocap)**: captures what a game hands to FSR (color, depth, motion vectors, exposure, masks) through OptiScaler, for upscaler developers and testers.
- **[fsr4-upscaler-compare](https://github.com/zgauthier2000/fsr4-upscaler-compare)**: slider pages comparing upscalers on recorded game frames.
- **[dlss5-amd-split](https://github.com/zgauthier2000/dlss5-amd-split)**: a neural rendering model running on an AMD GPU, with a comparison page.
- **[esphome](https://github.com/zgauthier2000/esphome)**: an ESP32-S3 64x24 LED matrix display with MQTT and Home Assistant control.

## How I work

- AI coding agents write most of the code. I write their instructions and test rules, review the results and decide what ships.
- Nothing ships without automated checks, and release notes say what got worse as well as what improved.
