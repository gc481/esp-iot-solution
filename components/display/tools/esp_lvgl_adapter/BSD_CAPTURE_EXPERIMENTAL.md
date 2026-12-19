# BSD experimental RGB565 framebuffer copy (adapter 0.6.4)

This is an isolated BSD customization layered over upstream
`espressif/esp-iot-solution` commit
`e5536b2c672edddc96b8e1e4c761b8faf430be89` (component version `0.6.4`).
It is intentionally **disabled by default** with
`CONFIG_ESP_LVGL_ADAPTER_BSD_CAPTURE_EXPERIMENTAL=n`.

## What the code does

- Exposes `esp_lv_adapter_bsd_copy_rgb565(disp,dst,capacity,timeout_ms)`.
- Uses the adapter recursive LVGL mutex to serialize the copy against normal
  LVGL refresh callbacks. Returns `ESP_ERR_NOT_SUPPORTED` if disabled.
- Restricts the implementation to LVGL 9, ESP32-P4 MIPI DSI,
  `TRIPLE_PARTIAL`, rotation 0, exactly three full RGB565 buffers, and
  normal (not dummy-draw) operation.
- Copies `impl->disp_fb` into a caller-owned preallocated buffer.
- Does not allocate PSRAM, retain any framebuffer pointer, change DMA2D/PPA
  settings, change pipeline queues, modify the display update path, or write SD.
- The application must allocate at least `width*height*2` bytes in PSRAM
  before calling, and must write storage only **after the copy returns**.

## CRITICAL LIMITATIONS: this is a development prototype, not a feature

- `disp_fb` describes the adapter's most recently submitted front buffer;
  **this is not independently proven to be the exact frame currently being
  scanned by MIPI DSI** when the copy occurs.
- Locking LVGL protects the normal refresh path; **it does not intrinsically
  fence an asynchronous DMA2D/PPA operation or hardware framebuffer switch**.
  The source buffer coherence and cache state must be reviewed and verified.
- A ~1 MiB CPU copy temporarily holds the LVGL mutex, potentially delaying
  touch processing and refresh. Measure worst-case latency and abort if it is
  unacceptable.
- It does not record physical panel signaling defects that occur after the
  framebuffer is sent to the LCD.
- There is **no integration into BSD_Firmware**, no capture button, no
  SD writer hookup and no change to the stable dependency lock.

## Hardware gate

Before setting Kconfig to `y` or calling the new API:
1. Build the fork with the exact ESP-IDF and LVGL versions used by BSD.
2. Review pending async DMA completion and CPU cache invalidate behavior;
   confirm the source is immutable while copied and is the frame of interest.
3. Allocate a separate RGB565 720x720 scratch buffer in PSRAM. Keep LCD
   framebuffer pointers private to adapter.
4. Trigger copies from a non-LVGL worker task only with bounded mutex timeout;
   never hold SD locks over the copy.
5. Stress-test 4 batteries + 4 tanks while swiping, scroll and idle; repeat
   captures and compare fixed-screen image checksums with visually observed
   output.
6. Measure mutex hold time, touch delay, memory largest block, watchdog activity,
   display refresh, and SD hot-removal failures.
7. Do not merge this fork change into the production BSD dependency without
   review, passing embedded build, hardware tests and explicit approval.

## Update/maintenance rule

When Espressif releases an update, merge/rebase *upstream into the fork* and
review this isolated BSD commit series. Pin the exact fork commit SHA in a
validated project manifest override. Never edit generated
`managed_components/` directly.
