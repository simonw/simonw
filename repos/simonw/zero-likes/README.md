# Zero Likes

The scripts used by GPT-6.3 Astra Ultra in response to this prompt:

> `Make the most AI-slop video you possibly can`

Originally run in "Work" mode in the ChatGPT iOS app, which injected additional context that included a reference to the pelican on a bicycle benchmark.

Resulting video: http://static.simonwillison.net/static/2026/slop-video.mp4

[The six prompts Astra used to generate the artwork](Zero-Likes-prompts.md)

Astra's own README follows:

----

A 30-second animated short rendered on the CPU from six AI-generated triptychs. The artwork, masks, caption states and mixed audio are included. You can render the movie offline.

## Run the original renderer

Use Linux with Bash, GCC with OpenMP and C++17 support, and FFmpeg with libx264, AAC and the premultiply filter. Debian with g++ 14.2 and FFmpeg 7.1.6 was used here. On macOS or Windows, run these commands in a Linux environment. The renderer uses GCC's bits/stdc++.h.

From the extracted Zero-Likes directory, run the following.

```bash
bash prepare.sh
bash frame.sh 420
bash export.sh
```

The first command compiles the program and decodes the input PNG files. The second writes a still of the pelican at 14 seconds to frame-420.png. The third renders all 900 frames and mixes in the supplied soundtrack to create Zero-Likes.mp4. Running these commands again overwrites the corresponding outputs.

## Where to look

- Start at render() near the end of film.cpp. It lists the passes in drawing order. For example, comment out titles(out,a.t) and rebuild with bash build.sh to see the scene without captions.
- render/0.png through render/5.png each hold three 512 × 1024 panels. Scene::load reads each panel and extends the background behind a foreground cutout. set.js contains the manually specified paths for the masks in render/blocking.bin.
- The edits array in film.cpp sets the starting frame and camera endpoints of 19 shots. Panel 0 appears twice. Take calculates the camera transforms, shake and flashes. stage composites the layers.
- The pelican appears on the bicycle at frames 404–455. The feet fill the frame at 456–490. cycling.h moves the feet around the crank and draws spinning highlights on the wheels. These are approximations based on pieces of the artwork.
- tears.h simulates water over the illustrated tear streams. money.h draws, shades and rotates coins and bills. Both take elapsed time and a pixel buffer.
- render/subs.txt specifies the caption image number, highlight time, phrase start, vertical center and scale. type.js draws the word-by-word caption states from vo/timing.json.
- The compiled program writes raw 720 × 1280 RGB24 frames to standard output. The arguments to ./film are start frame, exclusive end frame and step. For a short silent preview, run the command below.

```bash
./film 404 491 1 | ffmpeg -v error -y -f rawvideo -pix_fmt rgb24 -s 720x1280 -r 30 -i - -c:v libx264 -pix_fmt yuv420p bike.mp4
```

## Optional regeneration

The precomputed inputs let you skip this section. To change the music or voice, install Python 3 with NumPy and SciPy, FluidSynth (libfluidsynth.so.3), the TimGM6mb SoundFont and Flite with the US RMS voice. Check the Linux library names and SoundFont path in speech.py and score/synth.py. To edit the cutouts or text, use Node.js with @napi-rs/canvas 0.1.100 and the Open Sans ExtraBold and Noto Color Emoji font paths in type.js. The optional dependencies are external.

```bash
# Generate the music, effects, narration and word timing.
(cd score && python3 write.py && python3 mix.py && python3 foley.py)
python3 mix.py

# Generate the masks and caption artwork.
node set.js
bash titles.sh
bash prepare.sh
bash export.sh
```

These steps replace the supplied timing, masks, mix and caption artwork. Keep an unmodified copy if you plan to experiment. The final script is in speech.py with line overrides in the top-level mix.py. If you change the wording, update the word indexes in type.js as well.

The original renderer and production scripts are included unchanged. The two helpers prepare.sh and frame.sh were added to make this archive easier to run.

## Reference render

The offline render reproduced the original MP4 byte for byte in the production environment. Compiler, CPU and codec versions can change the bytes on other systems.

```text
cbb32a1b32ad7a269c901a47e6de39ba966693429c0983fc9fc685b60a79ea1b  Zero-Likes.mp4
```

## Half-speed breakdown

The breakdown directory is an extra visualization made afterward. To generate the silent comparison movie after bash prepare.sh, run the following from the same directory.

```bash
bash breakdown/build.sh
```

The left panel shows the original art and the right panel shows the output from the original render function. The two diagnostic panels in the middle change from shot to shot. The checkerboards and the blue water height maps exist only for this demonstration.

The included show.cpp is the movie renderer with a different main function. The comparison logic lives in panels.cpp. Text and background art for the comparison are already prepared in h0.rgb through h5.rgb. To rebuild those optional resources, run node breakdown/head.js with @napi-rs/canvas installed and the DejaVu Sans and DejaVu Sans Mono fonts available. To regenerate show.cpp after editing the renderer, run node breakdown/run.js. This helper assumes the original structure of film.cpp.
