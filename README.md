# 📹 Steam Machine — Vaporwave Image Editor

Recreate the look of 1990s video by experimenting with simulated signal distortion.

## Run the English edition

Extract the archive. From the vaporwave folder, run `python3 -m http.server 8000 --bind 127.0.0.1` and open http://127.0.0.1:8000/ in a browser. Choose **Open Image**, drop or paste a photo, or select a sample. Try a preset, adjust the sliders, then choose **Export Image** to download a JPEG.

The English edition includes Vue 2.6.11 and the original site's sample gallery. Editing and exporting work offline. The original analytics scripts and community features contact external services when online. Availability depends on those services and browser permissions.

## Original project

[https://lab.magiconch.com/vaporwave/](https://lab.magiconch.com/vaporwave/?from=github)

## Why I built it

I made this while exploring ways to stylize photos. I couldn’t find the tool I wanted, so I built my own. **Adjustable controls** and a **live preview** make it faster to experiment with different looks.

## Share a preset

When you find a look you like, choose **Submit Public Preset** to share it. This uploads the current image as a preview. Approved presets appear in the public list.

The original project asks for four Chinese or Japanese characters. Its validation pattern is `/^[\u0800-\u9fa5]+$/`, which checks the character range but does not enforce length. Personal presets can also have English names in this edition.

## Have a photo for the sample gallery?

If you own the rights, you’re welcome to authorize me to display your photo along the bottom of the editor. Use the sample upload link in the app.

## Repository

[https://github.com/itorr/vaporwave](https://github.com/itorr/vaporwave)

## References

https://www.html5rocks.com/en/tutorials/canvas/imagefilters/

https://en.wikipedia.org/wiki/YUV

https://en.wikipedia.org/wiki/Convolution
