# Intel VAAPI playback test

This branch builds a Linux amd64 image with the Intel iHD driver. The regular image and its PyAV defaults are unchanged. The Intel build includes Debian's intel-media-va-driver-non-free package.

## Check the GPU first

Run this on the Docker host. The test generates four seconds of synthetic 720p HEVC Main 10 and E-AC-3 audio, serves it over loopback and checks the output codecs and frame count. CPU fallback is disabled. The test needs neither a media library nor a published port.

```sh
export RENDER_GID=$(stat -c %g /dev/dri/renderD128)
image=ghcr.io/cerede2000/mediaflow-proxy:intel-test
docker pull "$image" &&
docker run --rm --network none --device /dev/dri/renderD128 \
  --group-add "$RENDER_GID" -e LIBVA_DRIVER_NAME=iHD \
  "$image" python -m tests.intel_smoke
```

Look for `PASS Intel VAAPI`. To test the software pipeline separately, append `--cpu`. The CPU test cannot verify the driver.

## Enable on a test instance

Merge [compose.override.yml](compose.override.yml) into a stack that already has a service named `mediaflow`. Keep your API password, proxy rules and authentication in the base file. For a reproducible deployment, replace the moving tag with the digest printed by Docker.

```sh
docker compose -f compose.yml -f compose.override.yml config -q &&
docker compose -f compose.yml -f compose.override.yml up -d --no-deps mediaflow
```

To roll back, run `docker compose -f compose.yml up -d --no-deps mediaflow` with the original file alone. Regenerate playback links after changing settings.

## Playback policy

* `TRANSCODE_BACKEND=ffmpeg` selects this backend for HTTP `/proxy/stream?transcode=true`. HLS and Telegram keep their existing handlers.
* `FFMPEG_GENERATED_STREAMS=true` opts newly generated batch URLs into probing before encryption. This targets the `/generate_urls` calls used by AIOStreams. It applies to all clients of this instance with MKV, MP4, M4V or WebM filenames. An explicit `transcode=false` takes precedence. Leave this off for direct playback on a capable TV.
* Automatic mode sends H.264 8-bit 4:2:0 with AAC or no audio through the normal proxy. It also leaves PQ and HLG sources alone. There is no HDR tone mapping. An explicit conversion request rejects these HDR sources.
* Converted streams contain the first video track excluding cover art, and the first audio track if present. No embedded subtitles or additional languages are retained. For incompatible audio, FFmpeg produces stereo AAC. Compatible video is copied unless a time seek requires re-encoding.
* For converted fMP4, use `start` in seconds on a fresh request. Original byte offsets do not apply. Clients that only issue byte ranges may not seek correctly. This is a fixed compatibility policy, not Jellyfin device negotiation.
* `FFMPEG_MAX_SESSIONS` limits concurrent probes and conversions across workers sharing the container's temporary directory. Excess requests return 503. Set `FFMPEG_CPU_FALLBACK=true` to allow a software retry if the GPU cannot start. A failure after playback starts ends the response.
