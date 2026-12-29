# RealSense component

`RealSenseSensor(SensorBase)` provides pyrealsense2 capture for the camera service
and runtime sensors. Demonstration collection is outside this repository.

## Installation

Install into the existing hardware environment from the repository root:

```bash
uv pip install --python envs/yam/.venv/bin/python -e '.[realsense]'
```

The reference environment uses Python 3.12 and pyrealsense2 2.58.3.10794. Install the SDK in the environment instead of copying
it into the component directory. Bind devices by serial number; `get_device_ids()` enumerates without resetting them.
Construction neither imports pyrealsense2 nor opens USB; `start()` opens the pipeline and `close()` releases it.

## Frames and parameters

- `read()` returns an RGB uint8 `SensorFrame`; sequence comes from the RGB frame and time is host reception time.
- `capture()` also returns optional uint16 depth, meters-per-unit scale and Unix/monotonic timestamps for the same frame.
- `read_with_timestamp()` exposes RGB/depth/Unix seconds for direct diagnostic use.
  The camera service uses the shared `read() -> SensorFrame` interface.
- `camera_serial` binds the device; `width`, `height` and `fps` explicitly select the stream.
- `enable_depth`, `align_depth`, `flip`, `exposure_us` and `white_balance` follow configuration.
- The component defaults to 640×480, 30 Hz and RGB only; component YAML explicitly
  selects capture settings.

With the default `background: true`, the component captures in the background and network requests read the latest cache,
without sequentially waiting for each camera's next frame. Repeated cache reads retain identical timestamps and sequences.
Set `background: false` to call `capture()` synchronously without a capture worker.

First-frame waiting and `max_frame_age_sec` stall handling remain. SDK exceptions propagate to readers;
unlike the old network implementation, the pipeline is not silently restarted and devices/resolutions are not changed automatically.

Configuration lives in `manimux/configs/embodiment/sensor/realsense.yaml`. The YAM example binds camera serials in
`manimux/configs/local/yam_example.yaml`; the service entry point also converts the legacy `device_id` field.
Both configuration routes call the same component; there is no second RealSense pipeline implementation.

For camera services launched with `--experiment` or `--config`, each entry in the camera preset
can supply `options`, for example `cameras.d405_front.options.exposure_us` and
`white_balance`. These override component capture settings; explicit
station component bindings take precedence. Editing one entry affects only that
stream. Every experiment referencing the preset inherits its overrides.

`exposure_us` selects manual exposure and disables auto exposure; `white_balance`
selects manual white balance and disables auto white balance. Omitting a setting or
using `null` leaves that device control untouched; it does not restore a factory
default. Overrides apply when the camera service starts, not while it is running.

See [camera recipes and the full supported option list](../../../configs/embodiment/sensor/cameras/README.md).

## Optional RGB metadata

Set `collect_metadata=True` when constructing a sensor to include frame metadata
in `read_capture()`. Metadata collection defaults to off. Unsupported fields
are `None`. Read `actual_exposure_us` for the measured exposure of that frame.

Device sensor and frame timestamps use microseconds. The SDK timestamp uses
milliseconds and carries its clock domain. Host arrival time uses Unix
milliseconds. Align the clocks before comparing timestamps across domains.
