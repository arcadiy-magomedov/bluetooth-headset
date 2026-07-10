# Bluetooth Motorcycle Headset Modular Prototype Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Собрать и проверить модульный прототип FM/Bluetooth-мотогарнитуры с раздельным battery pack, voice prompts, automatic FM ducking и magnetic cradle до проектирования компактных продуктовых PCB.

**Architecture:** Portable C11 firmware core тестируется на Windows host и подключается к STM32Cube HAL через узкие hardware ports. Hardware prototype состоит из NUCLEO-G0B1RE, BM83 breakout, большой 2-layer main carrier PCB, отдельной BQ24075 battery board и измеряемых magnetic connector fixtures; carrier boards имеют headers и test points, а не продуктовые габариты.

**Tech Stack:** KiCad 9, `kicad-cli`, STM32CubeMX/STM32CubeCLT, ARM GCC, CMake, CTest, C11, Python 3.12, PowerShell, STM32 HAL, BM83 UART, RDA5807FP I²C, W25Q16JV SPI, TPA6130A2 I²C.

---

## Scope and execution rules

- Этот plan реализует только Phase 1 из `docs/superpowers/specs/2026-07-10-bluetooth-motorcycle-headset-design.md`.
- Не проектировать компактные main/battery/cradle production PCBs.
- Не добавлять microphone, calls, intercom, app, display, TTS или ANC.
- Не выбирать footprint магнитного connector по фотографии продавца. Сначала купить sample, измерить, затем создать fixture footprint.
- Выполнять firmware по TDD: failing host test → minimal implementation → passing test → target integration.
- После каждого task делать локальный commit. Не выполнять `git push`.

## Planned file structure

```text
CMakeLists.txt
cmake/
  arm-none-eabi-gcc.cmake
docs/
  bringup/
    procurement.md
    reference-registers.md
    nucleo-pin-map.csv
    prototype-wiring.md
    bench-log.md
    acceptance-matrix.md
    mechanical-fixture.md
hardware/
  libraries/
    bluetooth-headset.kicad_sym
    bluetooth-headset.pretty/
  prototype/
    interconnect/
      bluetooth-headset-prototype.kicad_pro
      bluetooth-headset-prototype.kicad_sch
      sheets/
        power.kicad_sch
        controller.kicad_sch
        bluetooth.kicad_sch
        fm.kicad_sch
        audio.kicad_sch
        cradle.kicad_sch
    main-carrier/
      main-carrier.kicad_pro
      main-carrier.kicad_sch
      main-carrier.kicad_pcb
    battery-board/
      battery-board.kicad_pro
      battery-board.kicad_sch
      battery-board.kicad_pcb
    connector-fixtures/
      connector-fixtures.kicad_pro
      connector-fixtures.kicad_sch
      connector-fixtures.kicad_pcb
firmware/
  CMakeLists.txt
  include/headset/
    prompt_id.h
    battery_status.h
    version.h
    power_sm.h
    ui_gestures.h
    audio_policy.h
    settings.h
    fault_manager.h
    battery_monitor.h
    ports.h
    app_controller.h
    ima_adpcm.h
    prompt_player.h
    w25q16.h
    rda5807.h
    tpa6130.h
    bm83.h
  src/
    version.c
    power_sm.c
    ui_gestures.c
    audio_policy.c
    settings.c
    crc32.c
    fault_manager.c
    battery_monitor.c
    app_controller.c
    ima_adpcm.c
    prompt_player.c
    w25q16.c
    rda5807.c
    tpa6130.c
    bm83.c
  tests/
    CMakeLists.txt
    test_harness.h
    test_version.c
    test_power_sm.c
    test_ui_gestures.c
    test_audio_policy.c
    test_settings.c
    test_fault_manager.c
    test_battery_monitor.c
    test_ima_adpcm.c
    test_app_controller.c
    test_w25q16.c
    test_prompt_player.c
    test_rda5807.c
    test_tpa6130.c
    test_bm83.c
  assets/prompts/
    manifest.json
  generated/
    prompt_index.h
    prompt_index.c
    prompt_image.bin
  tools/
    generate_prompt_wavs.ps1
    pack_prompts.py
    tests/test_pack_prompts.py
  target/nucleo_g0b1re/
    headset-prototype.ioc
    CMakeLists.txt
    Core/
    Drivers/
    platform_stm32.c
    platform_stm32.h
tools/
  test-host.ps1
  build-target.ps1
  validate-hardware.ps1
```

## Task 1: Create repository build and test scaffold

**Files:**
- Modify: `.gitignore`
- Create: `CMakeLists.txt`
- Create: `firmware/CMakeLists.txt`
- Create: `firmware/include/headset/version.h`
- Create: `firmware/src/version.c`
- Create: `firmware/tests/CMakeLists.txt`
- Create: `firmware/tests/test_harness.h`
- Create: `firmware/tests/test_version.c`
- Create: `docs/bringup/bench-log.md`
- Create: `tools/test-host.ps1`

- [ ] **Step 1: Verify the required command-line interfaces**

Run:

```powershell
cmake --version
kicad-cli --version
kicad-cli sch erc --help
kicad-cli pcb drc --help
```

Expected: CMake is at least 3.24, KiCad reports major version 9, and both ERC/DRC help pages list `--exit-code-violations`. Record the exact versions in `docs/bringup/bench-log.md` when that file is created.

Create `docs/bringup/bench-log.md` now with a dated `Toolchain baseline` section and record the command outputs before continuing.

- [ ] **Step 2: Add the failing smoke test**

```c
// firmware/tests/test_version.c
#include "test_harness.h"
#include "headset/version.h"

int main(void)
{
    TEST_ASSERT_STRING_EQ("prototype-v1", headset_build_id());
    return test_finish();
}
```

```c
// firmware/tests/test_harness.h
#pragma once

#include <stdio.h>
#include <string.h>

static int test_failures;

#define TEST_ASSERT_TRUE(expr)                                                   \
    do {                                                                         \
        if (!(expr)) {                                                           \
            fprintf(stderr, "%s:%d assertion failed: %s\n",                     \
                    __FILE__, __LINE__, #expr);                                  \
            ++test_failures;                                                     \
        }                                                                        \
    } while (0)

#define TEST_ASSERT_EQ_INT(expected, actual)                                     \
    do {                                                                         \
        long e_ = (long)(expected);                                               \
        long a_ = (long)(actual);                                                 \
        if (e_ != a_) {                                                          \
            fprintf(stderr, "%s:%d expected %ld, got %ld\n",                    \
                    __FILE__, __LINE__, e_, a_);                                 \
            ++test_failures;                                                     \
        }                                                                        \
    } while (0)

#define TEST_ASSERT_STRING_EQ(expected, actual)                                  \
    do {                                                                         \
        const char *e_ = (expected);                                              \
        const char *a_ = (actual);                                                \
        if (strcmp(e_, a_) != 0) {                                                \
            fprintf(stderr, "%s:%d expected \"%s\", got \"%s\"\n",              \
                    __FILE__, __LINE__, e_, a_);                                 \
            ++test_failures;                                                     \
        }                                                                        \
    } while (0)

static int test_finish(void)
{
    return test_failures == 0 ? 0 : 1;
}
```

- [ ] **Step 3: Add CMake files without `version.c` and verify the test build fails**

```cmake
# CMakeLists.txt
cmake_minimum_required(VERSION 3.24)
project(bluetooth_headset LANGUAGES C)

include(CTest)
add_subdirectory(firmware)
```

```cmake
# firmware/CMakeLists.txt
add_library(headset_core STATIC)
target_include_directories(headset_core PUBLIC include)
target_compile_features(headset_core PUBLIC c_std_11)

if(MSVC)
    target_compile_options(headset_core PRIVATE /W4 /WX)
else()
    target_compile_options(headset_core PRIVATE -Wall -Wextra -Werror -Wpedantic)
endif()

if(BUILD_TESTING)
    add_subdirectory(tests)
endif()
```

```cmake
# firmware/tests/CMakeLists.txt
add_executable(test_version test_version.c)
target_include_directories(test_version PRIVATE .)
target_link_libraries(test_version PRIVATE headset_core)
add_test(NAME test_version COMMAND test_version)
```

Run:

```powershell
cmake -S . -B build\host -DBUILD_TESTING=ON
cmake --build build\host
```

Expected: build fails because `headset/version.h` or `headset_build_id` is missing.

- [ ] **Step 4: Add the minimal version implementation**

```c
// firmware/include/headset/version.h
#pragma once

const char *headset_build_id(void);
```

```c
// firmware/src/version.c
#include "headset/version.h"

const char *headset_build_id(void)
{
    return "prototype-v1";
}
```

Add `src/version.c` to `headset_core`:

```cmake
target_sources(headset_core PRIVATE src/version.c)
```

- [ ] **Step 5: Add the host test wrapper**

```powershell
# tools/test-host.ps1
$ErrorActionPreference = 'Stop'
$root = Split-Path -Parent $PSScriptRoot

cmake -S $root -B "$root\build\host" -DBUILD_TESTING=ON
cmake --build "$root\build\host" --config Debug
ctest --test-dir "$root\build\host" -C Debug --output-on-failure
```

- [ ] **Step 6: Run the host suite**

Run:

```powershell
.\tools\test-host.ps1
```

Expected: `100% tests passed, 0 tests failed`.

- [ ] **Step 7: Update `.gitignore`**

```gitignore
.superpowers/
build/
hardware/**/exports/
hardware/**/*-backups/
hardware/**/~*.lck
*.kicad_prl
*.kicad_sch-bak
*.kicad_pcb-bak
firmware/assets/prompts/generated-wav/
```

- [ ] **Step 8: Commit**

```powershell
git add .gitignore CMakeLists.txt firmware tools docs/bringup/bench-log.md
git commit -m "build: add firmware test scaffold"
```

## Task 2: Implement the power state machine

**Files:**
- Create: `firmware/include/headset/battery_status.h`
- Create: `firmware/include/headset/prompt_id.h`
- Create: `firmware/include/headset/power_sm.h`
- Create: `firmware/src/power_sm.c`
- Create: `firmware/tests/test_power_sm.c`
- Modify: `firmware/CMakeLists.txt`
- Modify: `firmware/tests/CMakeLists.txt`

- [ ] **Step 1: Write failing transition tests**

```c
// firmware/tests/test_power_sm.c
#include "test_harness.h"
#include "headset/power_sm.h"

static void test_boot_and_shutdown(void)
{
    power_sm_t sm = power_sm_init();

    power_result_t r = power_sm_handle(&sm, POWER_EVT_LONG_PRESS);
    TEST_ASSERT_EQ_INT(POWER_BOOT, r.state);
    TEST_ASSERT_TRUE(r.enable_source_rails);
    TEST_ASSERT_TRUE(r.enable_audio_rails);

    r = power_sm_handle(&sm, POWER_EVT_BOOT_OK);
    TEST_ASSERT_EQ_INT(POWER_RUNNING, r.state);
    TEST_ASSERT_EQ_INT(PROMPT_POWER_ON, r.prompt);

    r = power_sm_handle(&sm, POWER_EVT_LONG_PRESS);
    TEST_ASSERT_EQ_INT(POWER_SAFE_SHUTDOWN, r.state);
    TEST_ASSERT_EQ_INT(PROMPT_POWER_OFF, r.prompt);
    TEST_ASSERT_TRUE(r.persist_settings);
    TEST_ASSERT_TRUE(!r.enable_source_rails);
    TEST_ASSERT_TRUE(r.enable_audio_rails);

    r = power_sm_handle(&sm, POWER_EVT_PROMPT_FINISHED);
    TEST_ASSERT_EQ_INT(POWER_OFF_STANDBY, r.state);
    TEST_ASSERT_TRUE(!r.enable_audio_rails);
}

static void test_charging_lock(void)
{
    power_sm_t sm = power_sm_init();
    power_sm_handle(&sm, POWER_EVT_LONG_PRESS);
    power_sm_handle(&sm, POWER_EVT_BOOT_OK);

    power_result_t r = power_sm_handle(&sm, POWER_EVT_USB_PRESENT);
    TEST_ASSERT_EQ_INT(POWER_CHARGING_LOCK, r.state);
    TEST_ASSERT_EQ_INT(PROMPT_CHARGING, r.prompt);
    TEST_ASSERT_TRUE(r.persist_settings);
    TEST_ASSERT_TRUE(!r.enable_source_rails);
    TEST_ASSERT_TRUE(r.enable_audio_rails);

    r = power_sm_handle(&sm, POWER_EVT_PROMPT_FINISHED);
    TEST_ASSERT_TRUE(!r.enable_audio_rails);

    r = power_sm_handle(&sm, POWER_EVT_USB_REMOVED);
    TEST_ASSERT_EQ_INT(POWER_OFF_STANDBY, r.state);
}

static void test_low_battery_warning_and_shutdown(void)
{
    power_sm_t sm = power_sm_init();
    power_sm_handle(&sm, POWER_EVT_LONG_PRESS);
    power_sm_handle(&sm, POWER_EVT_BOOT_OK);

    power_result_t r = power_sm_handle(&sm, POWER_EVT_BATTERY_WARNING);
    TEST_ASSERT_EQ_INT(POWER_RUNNING, r.state);
    TEST_ASSERT_EQ_INT(PROMPT_BATTERY_LOW, r.prompt);

    r = power_sm_handle(&sm, POWER_EVT_BATTERY_CRITICAL);
    TEST_ASSERT_EQ_INT(POWER_SAFE_SHUTDOWN, r.state);
    TEST_ASSERT_EQ_INT(PROMPT_BATTERY_LOW, r.prompt);
    TEST_ASSERT_TRUE(r.persist_settings);
}

int main(void)
{
    test_boot_and_shutdown();
    test_charging_lock();
    test_low_battery_warning_and_shutdown();
    return test_finish();
}
```

- [ ] **Step 2: Register the test and verify it fails**

```cmake
add_executable(test_power_sm test_power_sm.c)
target_include_directories(test_power_sm PRIVATE .)
target_link_libraries(test_power_sm PRIVATE headset_core)
add_test(NAME test_power_sm COMMAND test_power_sm)
```

Run: `.\tools\test-host.ps1`
Expected: compile failure because `power_sm.h` does not exist.

- [ ] **Step 3: Add prompt IDs and the minimal state machine**

```c
// firmware/include/headset/battery_status.h
#pragma once

typedef enum {
    BATTERY_OK = 0,
    BATTERY_WARN,
    BATTERY_SHUTDOWN
} battery_status_t;
```

```c
// firmware/include/headset/prompt_id.h
#pragma once

typedef enum {
    PROMPT_NONE = 0,
    PROMPT_POWER_ON,
    PROMPT_POWER_OFF,
    PROMPT_CHARGING,
    PROMPT_PAIRING,
    PROMPT_CONNECTED,
    PROMPT_DISCONNECTED,
    PROMPT_PAIRING_FAILED,
    PROMPT_BLUETOOTH_UNAVAILABLE,
    PROMPT_RADIO_ON,
    PROMPT_RADIO_OFF,
    PROMPT_SEARCH_NEXT,
    PROMPT_SEARCH_PREVIOUS,
    PROMPT_RADIO_ERROR,
    PROMPT_BATTERY_LOW
} prompt_id_t;
```

```c
// firmware/include/headset/power_sm.h
#pragma once

#include <stdbool.h>
#include "headset/prompt_id.h"

typedef enum {
    POWER_OFF_STANDBY = 0,
    POWER_BOOT,
    POWER_RUNNING,
    POWER_CHARGING_LOCK,
    POWER_SAFE_SHUTDOWN
} power_state_t;

typedef enum {
    POWER_EVT_LONG_PRESS = 0,
    POWER_EVT_BOOT_OK,
    POWER_EVT_USB_PRESENT,
    POWER_EVT_USB_REMOVED,
    POWER_EVT_BATTERY_WARNING,
    POWER_EVT_BATTERY_CRITICAL,
    POWER_EVT_PROMPT_FINISHED
} power_event_t;

typedef struct {
    power_state_t state;
    prompt_id_t shutdown_prompt;
    bool waiting_for_prompt;
} power_sm_t;

typedef struct {
    power_state_t state;
    prompt_id_t prompt;
    bool enable_source_rails;
    bool enable_audio_rails;
    bool persist_settings;
} power_result_t;

power_sm_t power_sm_init(void);
power_result_t power_sm_handle(power_sm_t *sm, power_event_t event);
```

```c
// firmware/src/power_sm.c
#include "headset/power_sm.h"

static power_result_t result_for(const power_sm_t *sm, prompt_id_t prompt,
                                 bool persist)
{
    power_result_t result = {
        .state = sm->state,
        .prompt = prompt,
        .enable_source_rails =
            sm->state == POWER_BOOT ||
            sm->state == POWER_RUNNING,
        .enable_audio_rails =
            sm->state == POWER_BOOT ||
            sm->state == POWER_RUNNING ||
            (sm->state == POWER_SAFE_SHUTDOWN && sm->waiting_for_prompt) ||
            (sm->state == POWER_CHARGING_LOCK && sm->waiting_for_prompt),
        .persist_settings = persist
    };
    return result;
}

power_sm_t power_sm_init(void)
{
    power_sm_t sm = {
        .state = POWER_OFF_STANDBY,
        .shutdown_prompt = PROMPT_NONE,
        .waiting_for_prompt = false
    };
    return sm;
}

power_result_t power_sm_handle(power_sm_t *sm, power_event_t event)
{
    if (event == POWER_EVT_USB_PRESENT) {
        sm->state = POWER_CHARGING_LOCK;
        sm->waiting_for_prompt = true;
        return result_for(sm, PROMPT_CHARGING, true);
    }

    if (event == POWER_EVT_BATTERY_WARNING && sm->state == POWER_RUNNING) {
        return result_for(sm, PROMPT_BATTERY_LOW, false);
    }

    if (event == POWER_EVT_BATTERY_CRITICAL && sm->state == POWER_RUNNING) {
        sm->state = POWER_SAFE_SHUTDOWN;
        sm->shutdown_prompt = PROMPT_BATTERY_LOW;
        sm->waiting_for_prompt = true;
        return result_for(sm, PROMPT_BATTERY_LOW, true);
    }

    switch (sm->state) {
    case POWER_OFF_STANDBY:
        if (event == POWER_EVT_LONG_PRESS) {
            sm->state = POWER_BOOT;
        }
        break;
    case POWER_BOOT:
        if (event == POWER_EVT_BOOT_OK) {
            sm->state = POWER_RUNNING;
            return result_for(sm, PROMPT_POWER_ON, false);
        }
        break;
    case POWER_RUNNING:
        if (event == POWER_EVT_LONG_PRESS) {
            sm->state = POWER_SAFE_SHUTDOWN;
            sm->shutdown_prompt = PROMPT_POWER_OFF;
            sm->waiting_for_prompt = true;
            return result_for(sm, PROMPT_POWER_OFF, true);
        }
        break;
    case POWER_CHARGING_LOCK:
        if (event == POWER_EVT_PROMPT_FINISHED) {
            sm->waiting_for_prompt = false;
        } else if (event == POWER_EVT_USB_REMOVED) {
            sm->state = POWER_OFF_STANDBY;
            sm->waiting_for_prompt = false;
        }
        break;
    case POWER_SAFE_SHUTDOWN:
        if (event == POWER_EVT_PROMPT_FINISHED) {
            sm->state = POWER_OFF_STANDBY;
            sm->waiting_for_prompt = false;
        }
        break;
    }

    return result_for(sm, PROMPT_NONE, false);
}
```

Add `src/power_sm.c` to `headset_core`.

- [ ] **Step 4: Run the tests**

Run: `.\tools\test-host.ps1`
Expected: `test_power_sm` passes.

- [ ] **Step 5: Commit**

```powershell
git add firmware
git commit -m "feat: add power state machine"
```

## Task 3: Implement glove-friendly UI gestures

**Files:**
- Create: `firmware/include/headset/ui_gestures.h`
- Create: `firmware/src/ui_gestures.c`
- Create: `firmware/tests/test_ui_gestures.c`
- Modify: `firmware/CMakeLists.txt`
- Modify: `firmware/tests/CMakeLists.txt`

- [ ] **Step 1: Write failing gesture tests**

```c
// firmware/tests/test_ui_gestures.c
#include "test_harness.h"
#include "headset/ui_gestures.h"

static ui_event_t tick(ui_gestures_t *ui, bool encoder, bool prev, bool next,
                       unsigned ms)
{
    ui_sample_t sample = {
        .encoder_pressed = encoder,
        .seek_previous_pressed = prev,
        .seek_next_pressed = next
    };
    return ui_gestures_update(ui, sample, ms);
}

static void test_encoder_short_press_toggles_radio(void)
{
    ui_gestures_t ui = ui_gestures_init();
    tick(&ui, true, false, false, 100);
    TEST_ASSERT_EQ_INT(UI_EVT_TOGGLE_RADIO,
                       tick(&ui, false, false, false, 10));
}

static void test_encoder_two_seconds_toggles_power_once(void)
{
    ui_gestures_t ui = ui_gestures_init();
    TEST_ASSERT_EQ_INT(UI_EVT_NONE,
                       tick(&ui, true, false, false, 1990));
    TEST_ASSERT_EQ_INT(UI_EVT_POWER_TOGGLE,
                       tick(&ui, true, false, false, 10));
    TEST_ASSERT_EQ_INT(UI_EVT_NONE,
                       tick(&ui, true, false, false, 500));
}

static void test_both_seek_buttons_enter_pairing(void)
{
    ui_gestures_t ui = ui_gestures_init();
    TEST_ASSERT_EQ_INT(UI_EVT_NONE,
                       tick(&ui, false, true, true, 2990));
    TEST_ASSERT_EQ_INT(UI_EVT_ENTER_PAIRING,
                       tick(&ui, false, true, true, 10));
}

static void test_seek_chord_never_emits_single_seek_on_release(void)
{
    ui_gestures_t ui = ui_gestures_init();
    tick(&ui, false, true, true, 3000);
    TEST_ASSERT_EQ_INT(UI_EVT_NONE,
                       tick(&ui, false, false, false, 10));

    ui = ui_gestures_init();
    tick(&ui, false, true, true, 500);
    TEST_ASSERT_EQ_INT(UI_EVT_NONE,
                       tick(&ui, false, false, false, 10));
}

static void test_single_seek_emits_on_release(void)
{
    ui_gestures_t ui = ui_gestures_init();
    tick(&ui, false, false, true, 80);
    TEST_ASSERT_EQ_INT(UI_EVT_SEEK_NEXT,
                       tick(&ui, false, false, false, 10));
}

int main(void)
{
    test_encoder_short_press_toggles_radio();
    test_encoder_two_seconds_toggles_power_once();
    test_both_seek_buttons_enter_pairing();
    test_seek_chord_never_emits_single_seek_on_release();
    test_single_seek_emits_on_release();
    return test_finish();
}
```

- [ ] **Step 2: Run the suite and verify the test fails to compile**

Run: `.\tools\test-host.ps1`
Expected: missing `ui_gestures.h`.

- [ ] **Step 3: Implement the gesture interpreter**

```c
// firmware/include/headset/ui_gestures.h
#pragma once

#include <stdbool.h>
#include <stdint.h>

typedef enum {
    UI_EVT_NONE = 0,
    UI_EVT_TOGGLE_RADIO,
    UI_EVT_POWER_TOGGLE,
    UI_EVT_SEEK_PREVIOUS,
    UI_EVT_SEEK_NEXT,
    UI_EVT_ENTER_PAIRING
} ui_event_t;

typedef struct {
    bool encoder_pressed;
    bool seek_previous_pressed;
    bool seek_next_pressed;
} ui_sample_t;

typedef struct {
    uint32_t encoder_ms;
    uint32_t both_seek_ms;
    bool encoder_long_emitted;
    bool pairing_emitted;
    bool seek_chord_active;
    bool previous_was_pressed;
    bool next_was_pressed;
} ui_gestures_t;

ui_gestures_t ui_gestures_init(void);
ui_event_t ui_gestures_update(ui_gestures_t *ui, ui_sample_t sample,
                              uint32_t elapsed_ms);
```

```c
// firmware/src/ui_gestures.c
#include "headset/ui_gestures.h"

ui_gestures_t ui_gestures_init(void)
{
    ui_gestures_t ui = {0};
    return ui;
}

ui_event_t ui_gestures_update(ui_gestures_t *ui, ui_sample_t sample,
                              uint32_t elapsed_ms)
{
    if (sample.encoder_pressed) {
        ui->encoder_ms += elapsed_ms;
        if (!ui->encoder_long_emitted && ui->encoder_ms >= 2000U) {
            ui->encoder_long_emitted = true;
            return UI_EVT_POWER_TOGGLE;
        }
    } else {
        if (ui->encoder_ms > 0U && !ui->encoder_long_emitted) {
            ui->encoder_ms = 0U;
            return UI_EVT_TOGGLE_RADIO;
        }
        ui->encoder_ms = 0U;
        ui->encoder_long_emitted = false;
    }

    if (sample.seek_previous_pressed && sample.seek_next_pressed) {
        ui->seek_chord_active = true;
        ui->both_seek_ms += elapsed_ms;
        ui->previous_was_pressed = false;
        ui->next_was_pressed = false;
        if (!ui->pairing_emitted && ui->both_seek_ms >= 3000U) {
            ui->pairing_emitted = true;
            return UI_EVT_ENTER_PAIRING;
        }
        return UI_EVT_NONE;
    }

    if (ui->seek_chord_active) {
        if (!sample.seek_previous_pressed && !sample.seek_next_pressed) {
            ui->seek_chord_active = false;
            ui->both_seek_ms = 0U;
            ui->pairing_emitted = false;
        }
        return UI_EVT_NONE;
    }

    {
        ui->both_seek_ms = 0U;
        ui->pairing_emitted = false;

        if (ui->previous_was_pressed && !sample.seek_previous_pressed) {
            ui->previous_was_pressed = false;
            return UI_EVT_SEEK_PREVIOUS;
        }
        if (ui->next_was_pressed && !sample.seek_next_pressed) {
            ui->next_was_pressed = false;
            return UI_EVT_SEEK_NEXT;
        }
    }

    ui->previous_was_pressed = sample.seek_previous_pressed;
    ui->next_was_pressed = sample.seek_next_pressed;
    return UI_EVT_NONE;
}
```

- [ ] **Step 4: Run tests and commit**

Run: `.\tools\test-host.ps1`
Expected: all tests pass.

```powershell
git add firmware
git commit -m "feat: add headset control gestures"
```

## Task 4: Implement FM ducking and prompt priority

**Files:**
- Create: `firmware/include/headset/audio_policy.h`
- Create: `firmware/src/audio_policy.c`
- Create: `firmware/tests/test_audio_policy.c`
- Modify: `firmware/CMakeLists.txt`
- Modify: `firmware/tests/CMakeLists.txt`

- [ ] **Step 1: Write failing gain-ramp tests**

```c
// firmware/tests/test_audio_policy.c
#include "test_harness.h"
#include "headset/audio_policy.h"
#include "headset/battery_status.h"

static void test_bluetooth_ducks_fm_within_100_ms(void)
{
    audio_policy_t policy = audio_policy_init();
    for (int i = 0; i < 10; ++i) {
        audio_policy_step(&policy, true, false, 10);
    }
    TEST_ASSERT_EQ_INT(AUDIO_GAIN_FM_DUCKED, policy.fm_gain_q15);
    TEST_ASSERT_EQ_INT(AUDIO_GAIN_FULL, policy.bt_gain_q15);
}

static void test_fm_returns_in_1500_ms(void)
{
    audio_policy_t policy = audio_policy_init();
    for (int i = 0; i < 10; ++i) {
        audio_policy_step(&policy, true, false, 10);
    }
    for (int i = 0; i < 150; ++i) {
        audio_policy_step(&policy, false, false, 10);
    }
    TEST_ASSERT_EQ_INT(AUDIO_GAIN_FULL, policy.fm_gain_q15);
}

static void test_prompt_has_highest_priority(void)
{
    audio_policy_t policy = audio_policy_init();
    audio_policy_step(&policy, true, true, 100);
    TEST_ASSERT_EQ_INT(AUDIO_GAIN_FM_UNDER_PROMPT, policy.fm_gain_q15);
    TEST_ASSERT_EQ_INT(AUDIO_GAIN_BT_UNDER_PROMPT, policy.bt_gain_q15);
    TEST_ASSERT_EQ_INT(AUDIO_GAIN_FULL, policy.prompt_gain_q15);
}

int main(void)
{
    test_bluetooth_ducks_fm_within_100_ms();
    test_fm_returns_in_1500_ms();
    test_prompt_has_highest_priority();
    return test_finish();
}
```

- [ ] **Step 2: Verify failure, then implement fixed-point ramps**

```c
// firmware/include/headset/audio_policy.h
#pragma once

#include <stdbool.h>
#include <stdint.h>

enum {
    AUDIO_GAIN_FULL = 32767,
    AUDIO_GAIN_FM_DUCKED = 4125,
    AUDIO_GAIN_FM_UNDER_PROMPT = 2067,
    AUDIO_GAIN_BT_UNDER_PROMPT = 8231
};

typedef struct {
    int32_t fm_gain_q15;
    int32_t bt_gain_q15;
    int32_t prompt_gain_q15;
} audio_policy_t;

audio_policy_t audio_policy_init(void);
void audio_policy_step(audio_policy_t *policy, bool bluetooth_active,
                       bool prompt_active, uint32_t elapsed_ms);
```

```c
// firmware/src/audio_policy.c
#include "headset/audio_policy.h"

static int32_t ramp(int32_t current, int32_t target, uint32_t elapsed_ms,
                    uint32_t duration_ms)
{
    if (current == target) {
        return current;
    }

    int32_t step = (int32_t)((AUDIO_GAIN_FULL * elapsed_ms) / duration_ms);
    if (step < 1) {
        step = 1;
    }

    if (current < target) {
        int32_t next = current + step;
        return next > target ? target : next;
    }

    int32_t next = current - step;
    return next < target ? target : next;
}

audio_policy_t audio_policy_init(void)
{
    audio_policy_t policy = {
        .fm_gain_q15 = AUDIO_GAIN_FULL,
        .bt_gain_q15 = AUDIO_GAIN_FULL,
        .prompt_gain_q15 = 0
    };
    return policy;
}

void audio_policy_step(audio_policy_t *policy, bool bluetooth_active,
                       bool prompt_active, uint32_t elapsed_ms)
{
    int32_t fm_target = AUDIO_GAIN_FULL;
    int32_t bt_target = AUDIO_GAIN_FULL;
    int32_t prompt_target = 0;
    uint32_t fm_duration = bluetooth_active ? 100U : 1500U;

    if (prompt_active) {
        fm_target = AUDIO_GAIN_FM_UNDER_PROMPT;
        bt_target = AUDIO_GAIN_BT_UNDER_PROMPT;
        prompt_target = AUDIO_GAIN_FULL;
        fm_duration = 100U;
    } else if (bluetooth_active) {
        fm_target = AUDIO_GAIN_FM_DUCKED;
    }

    policy->fm_gain_q15 =
        ramp(policy->fm_gain_q15, fm_target, elapsed_ms, fm_duration);
    policy->bt_gain_q15 =
        ramp(policy->bt_gain_q15, bt_target, elapsed_ms, 100U);
    policy->prompt_gain_q15 =
        ramp(policy->prompt_gain_q15, prompt_target, elapsed_ms, 50U);
}
```

- [ ] **Step 3: Run tests and commit**

Run: `.\tools\test-host.ps1`
Expected: duck reaches target by 100 ms and releases by 1500 ms.

```powershell
git add firmware
git commit -m "feat: add audio priority policy"
```

## Task 5: Implement persistent settings with CRC and delayed writes

**Files:**
- Create: `firmware/include/headset/settings.h`
- Create: `firmware/src/settings.c`
- Create: `firmware/src/crc32.c`
- Create: `firmware/tests/test_settings.c`
- Modify: `firmware/CMakeLists.txt`
- Modify: `firmware/tests/CMakeLists.txt`

- [ ] **Step 1: Write tests for corruption fallback and the 2-second delay**

```c
// firmware/tests/test_settings.c
#include <string.h>
#include "test_harness.h"
#include "headset/settings.h"

typedef struct {
    settings_record_t slots[SETTINGS_SLOT_COUNT];
    bool valid[SETTINGS_SLOT_COUNT];
    unsigned writes;
} fake_flash_t;

static bool fake_read(void *context, unsigned slot, settings_record_t *record)
{
    fake_flash_t *flash = context;
    if (!flash->valid[slot]) {
        return false;
    }
    *record = flash->slots[slot];
    return true;
}

static bool fake_write(void *context, unsigned slot,
                       const settings_record_t *record)
{
    fake_flash_t *flash = context;
    flash->slots[slot] = *record;
    flash->valid[slot] = true;
    ++flash->writes;
    return true;
}

static void test_delayed_commit(void)
{
    fake_flash_t flash = {0};
    settings_storage_t storage = {fake_read, fake_write, &flash};
    settings_manager_t manager = settings_manager_init(storage);

    settings_set_volume(&manager, 42);
    settings_tick(&manager, 1999);
    TEST_ASSERT_EQ_INT(0, flash.writes);
    settings_tick(&manager, 1);
    TEST_ASSERT_EQ_INT(1, flash.writes);
}

static void test_corrupt_latest_slot_falls_back(void)
{
    fake_flash_t flash = {0};
    settings_storage_t storage = {fake_read, fake_write, &flash};
    settings_manager_t manager = settings_manager_init(storage);

    settings_set_volume(&manager, 20);
    settings_flush(&manager);
    settings_set_volume(&manager, 50);
    settings_flush(&manager);

    flash.slots[2].crc32 ^= 1U;
    manager = settings_manager_init(storage);
    TEST_ASSERT_EQ_INT(20, settings_current(&manager)->volume);
}

int main(void)
{
    test_delayed_commit();
    test_corrupt_latest_slot_falls_back();
    return test_finish();
}
```

- [ ] **Step 2: Implement the storage contract and record layout**

```c
// firmware/include/headset/settings.h
#pragma once

#include <stdbool.h>
#include <stdint.h>

#define SETTINGS_SLOT_COUNT 8U
#define SETTINGS_MAGIC 0x48535431UL

typedef struct {
    uint32_t magic;
    uint32_t sequence;
    uint8_t volume;
    uint8_t fm_enabled;
    uint16_t fm_channel;
    uint32_t crc32;
} settings_record_t;

typedef bool (*settings_read_fn)(void *context, unsigned slot,
                                 settings_record_t *record);
typedef bool (*settings_write_fn)(void *context, unsigned slot,
                                  const settings_record_t *record);

typedef struct {
    settings_read_fn read;
    settings_write_fn write;
    void *context;
} settings_storage_t;

typedef struct {
    settings_storage_t storage;
    settings_record_t current;
    uint32_t dirty_ms;
    bool dirty;
} settings_manager_t;

settings_manager_t settings_manager_init(settings_storage_t storage);
const settings_record_t *settings_current(const settings_manager_t *manager);
void settings_set_volume(settings_manager_t *manager, uint8_t volume);
void settings_set_fm_enabled(settings_manager_t *manager, bool enabled);
void settings_set_fm_channel(settings_manager_t *manager, uint16_t channel);
void settings_tick(settings_manager_t *manager, uint32_t elapsed_ms);
bool settings_flush(settings_manager_t *manager);
uint32_t headset_crc32(const void *data, unsigned length);
```

Each logical slot maps to one dedicated erase page in the target backend. The backend `write` callback must erase only the destination page, program one record, read it back, and return `false` on erase/program/verify failure. This preserves the previous seven records if power disappears during a new write.

- [ ] **Step 3: Implement an 8-slot append journal**

Use these exact rules in `settings.c`:

```c
static bool record_is_valid(const settings_record_t *record)
{
    if (record->magic != SETTINGS_MAGIC) {
        return false;
    }
    settings_record_t copy = *record;
    uint32_t stored_crc = copy.crc32;
    copy.crc32 = 0;
    return headset_crc32(&copy, sizeof(copy)) == stored_crc;
}
```

`settings_manager_init` scans all eight slots, selects the valid record with the greatest sequence, or defaults to volume `32`, FM enabled, channel `0`, sequence `0`. `settings_flush` copies the current record, increments the copy's sequence, writes it to `next.sequence % SETTINGS_SLOT_COUNT`, calculates CRC with `crc32` zeroed, and replaces `current` plus clears `dirty` only after a successful write. With a fresh journal the first two writes therefore use slots 1 and 2. `settings_tick` calls `settings_flush` once `dirty_ms >= 2000`.

- [ ] **Step 4: Add a standard CRC-32 implementation**

```c
// firmware/src/crc32.c
#include <stdint.h>
#include "headset/settings.h"

uint32_t headset_crc32(const void *data, unsigned length)
{
    const uint8_t *bytes = data;
    uint32_t crc = 0xFFFFFFFFU;

    for (unsigned i = 0; i < length; ++i) {
        crc ^= bytes[i];
        for (unsigned bit = 0; bit < 8; ++bit) {
            uint32_t mask = (uint32_t)-(int32_t)(crc & 1U);
            crc = (crc >> 1U) ^ (0xEDB88320U & mask);
        }
    }
    return ~crc;
}
```

- [ ] **Step 5: Run tests and commit**

Run: `.\tools\test-host.ps1`
Expected: corruption fallback and delayed commit pass.

```powershell
git add firmware
git commit -m "feat: add durable settings journal"
```

## Task 6: Implement bounded fault recovery

**Files:**
- Create: `firmware/include/headset/fault_manager.h`
- Create: `firmware/src/fault_manager.c`
- Create: `firmware/tests/test_fault_manager.c`
- Modify: `firmware/CMakeLists.txt`
- Modify: `firmware/tests/CMakeLists.txt`

- [ ] **Step 1: Write failing recovery tests**

```c
// firmware/tests/test_fault_manager.c
#include "test_harness.h"
#include "headset/fault_manager.h"

int main(void)
{
    fault_manager_t faults = fault_manager_init();

    TEST_ASSERT_EQ_INT(FAULT_ACTION_RESET_BM83,
                       fault_manager_bm83_timeout(&faults));
    TEST_ASSERT_EQ_INT(FAULT_ACTION_RESET_BM83,
                       fault_manager_bm83_timeout(&faults));
    TEST_ASSERT_EQ_INT(FAULT_ACTION_DISABLE_BLUETOOTH,
                       fault_manager_bm83_timeout(&faults));

    TEST_ASSERT_EQ_INT(FAULT_ACTION_DISABLE_RADIO,
                       fault_manager_rda_bus_error(&faults));
    return test_finish();
}
```

- [ ] **Step 2: Implement exact retry limits**

```c
// firmware/include/headset/fault_manager.h
#pragma once

typedef enum {
    FAULT_ACTION_NONE = 0,
    FAULT_ACTION_RESET_BM83,
    FAULT_ACTION_DISABLE_BLUETOOTH,
    FAULT_ACTION_DISABLE_RADIO
} fault_action_t;

typedef struct {
    unsigned bm83_resets;
} fault_manager_t;

fault_manager_t fault_manager_init(void);
fault_action_t fault_manager_bm83_timeout(fault_manager_t *manager);
fault_action_t fault_manager_rda_bus_error(fault_manager_t *manager);
void fault_manager_bm83_recovered(fault_manager_t *manager);
```

```c
// firmware/src/fault_manager.c
#include "headset/fault_manager.h"

fault_manager_t fault_manager_init(void)
{
    fault_manager_t manager = {0};
    return manager;
}

fault_action_t fault_manager_bm83_timeout(fault_manager_t *manager)
{
    if (manager->bm83_resets < 2U) {
        ++manager->bm83_resets;
        return FAULT_ACTION_RESET_BM83;
    }
    return FAULT_ACTION_DISABLE_BLUETOOTH;
}

fault_action_t fault_manager_rda_bus_error(fault_manager_t *manager)
{
    (void)manager;
    return FAULT_ACTION_DISABLE_RADIO;
}

void fault_manager_bm83_recovered(fault_manager_t *manager)
{
    manager->bm83_resets = 0U;
}
```

- [ ] **Step 3: Run tests and commit**

```powershell
.\tools\test-host.ps1
git add firmware
git commit -m "feat: add bounded fault recovery"
```

## Task 7: Build the English voice-prompt asset pipeline

**Files:**
- Create: `firmware/assets/prompts/manifest.json`
- Create: `firmware/tools/generate_prompt_wavs.ps1`
- Create: `firmware/tools/pack_prompts.py`
- Create: `firmware/tools/tests/test_pack_prompts.py`
- Create/Generate: `firmware/generated/prompt_index.c`
- Create/Generate: `firmware/generated/prompt_index.h`
- Create/Generate: `firmware/generated/prompt_image.bin`
- Create: `firmware/include/headset/ima_adpcm.h`
- Create: `firmware/src/ima_adpcm.c`
- Create: `firmware/tests/test_ima_adpcm.c`
- Modify: `firmware/CMakeLists.txt`
- Modify: `firmware/tests/CMakeLists.txt`

- [ ] **Step 1: Add the exact prompt manifest**

```json
[
  {"id": 1, "symbol": "PROMPT_POWER_ON", "file": "power_on.wav", "text": "Power on"},
  {"id": 2, "symbol": "PROMPT_POWER_OFF", "file": "power_off.wav", "text": "Power off"},
  {"id": 3, "symbol": "PROMPT_CHARGING", "file": "charging.wav", "text": "Charging"},
  {"id": 4, "symbol": "PROMPT_PAIRING", "file": "pairing.wav", "text": "Pairing"},
  {"id": 5, "symbol": "PROMPT_CONNECTED", "file": "connected.wav", "text": "Connected"},
  {"id": 6, "symbol": "PROMPT_DISCONNECTED", "file": "disconnected.wav", "text": "Disconnected"},
  {"id": 7, "symbol": "PROMPT_PAIRING_FAILED", "file": "pairing_failed.wav", "text": "Pairing failed"},
  {"id": 8, "symbol": "PROMPT_BLUETOOTH_UNAVAILABLE", "file": "bluetooth_unavailable.wav", "text": "Bluetooth unavailable"},
  {"id": 9, "symbol": "PROMPT_RADIO_ON", "file": "radio_on.wav", "text": "Radio on"},
  {"id": 10, "symbol": "PROMPT_RADIO_OFF", "file": "radio_off.wav", "text": "Radio off"},
  {"id": 11, "symbol": "PROMPT_SEARCH_NEXT", "file": "search_next.wav", "text": "Searching next station"},
  {"id": 12, "symbol": "PROMPT_SEARCH_PREVIOUS", "file": "search_previous.wav", "text": "Searching previous station"},
  {"id": 13, "symbol": "PROMPT_RADIO_ERROR", "file": "radio_error.wav", "text": "Radio error"},
  {"id": 14, "symbol": "PROMPT_BATTERY_LOW", "file": "battery_low.wav", "text": "Battery low"}
]
```

- [ ] **Step 2: Generate controlled 16-kHz mono WAV files with Windows SAPI**

```powershell
# firmware/tools/generate_prompt_wavs.ps1
$ErrorActionPreference = 'Stop'
Add-Type -AssemblyName System.Speech

$root = Split-Path -Parent $PSScriptRoot
$manifest = Get-Content "$root\assets\prompts\manifest.json" | ConvertFrom-Json
$outDir = "$root\assets\prompts\generated-wav"
New-Item -ItemType Directory -Force -Path $outDir | Out-Null

$voiceName = 'Microsoft Zira Desktop'
$format = [System.Speech.AudioFormat.SpeechAudioFormatInfo]::new(
    16000,
    [System.Speech.AudioFormat.AudioBitsPerSample]::Sixteen,
    [System.Speech.AudioFormat.AudioChannel]::Mono
)

foreach ($prompt in ($manifest | Sort-Object id)) {
    $synth = New-Object System.Speech.Synthesis.SpeechSynthesizer
    $availableVoices = $synth.GetInstalledVoices().VoiceInfo.Name
    if ($voiceName -notin $availableVoices) {
        $synth.Dispose()
        throw "Required SAPI voice '$voiceName' is not installed."
    }
    $synth.SelectVoice($voiceName)
    $synth.Rate = 0
    $synth.Volume = 100
    $path = Join-Path $outDir $prompt.file
    $synth.SetOutputToWaveFile($path, $format)
    $synth.Speak($prompt.text)
    $synth.Dispose()
}
```

Run:

```powershell
powershell -ExecutionPolicy Bypass -File firmware\tools\generate_prompt_wavs.ps1
```

Expected: fourteen mono 16-kHz WAV files appear under the ignored `generated-wav` directory.
Record the SAPI voice name, Windows build, and SHA-256 of each generated WAV in `docs/bringup/bench-log.md`; SAPI output is controlled for this prototype workstation, not assumed bit-identical across Windows releases.

- [ ] **Step 3: Write the failing codec tests**

```c
// firmware/tests/test_ima_adpcm.c
#include <stdint.h>
#include "test_harness.h"
#include "headset/ima_adpcm.h"

int main(void)
{
    ima_adpcm_state_t state = {0, 0};
    TEST_ASSERT_EQ_INT(0, ima_adpcm_decode_nibble(&state, 0x0));
    TEST_ASSERT_TRUE(ima_adpcm_decode_nibble(&state, 0x7) > 0);

    state.predictor = 32760;
    state.step_index = 88;
    TEST_ASSERT_EQ_INT(32767, ima_adpcm_decode_nibble(&state, 0x7));
    return test_finish();
}
```

- [ ] **Step 4: Implement the standard IMA ADPCM nibble decoder**

`ima_adpcm.c` must contain the standard 89-entry step table and 16-entry index table. `ima_adpcm_decode_nibble` must:

1. calculate `difference = step >> 3`;
2. add `step >> 2`, `step >> 1`, and `step` for bits 0, 1, and 2;
3. add or subtract using bit 3;
4. clamp predictor to `[-32768, 32767]`;
5. update and clamp step index to `[0, 88]`.

```c
// firmware/include/headset/ima_adpcm.h
#pragma once

#include <stdint.h>

typedef struct {
    int predictor;
    int step_index;
} ima_adpcm_state_t;

int16_t ima_adpcm_decode_nibble(ima_adpcm_state_t *state, uint8_t nibble);
```

- [ ] **Step 5: Implement and test `pack_prompts.py`**

The script must:

- require Python 3.12;
- validate 16-bit mono 16-kHz WAV input;
- use the first PCM sample as the initial predictor with step index `0`;
- encode every remaining sample into standard IMA ADPCM and pack the earlier sample in the low nibble;
- write `prompt_image.bin`;
- write `prompt_index.h` plus `prompt_index.c` with `id`, `offset`, encoded byte `length`, initial predictor, initial step index, sample count, and CRC-32 of the encoded bytes;
- sort entries by numeric prompt ID;
- align each prompt start to 4 bytes using `0xFF` padding.

The generated header must expose this exact metadata shape:

```c
typedef struct {
    uint32_t offset;
    uint32_t length;
    uint32_t sample_count;
    uint32_t crc32;
    int16_t initial_predictor;
    uint8_t initial_step_index;
    uint8_t reserved;
} prompt_asset_t;

extern const prompt_asset_t g_prompt_assets[PROMPT_BATTERY_LOW + 1];
```

`prompt_index.c` defines that array, includes an all-zero entry for `PROMPT_NONE`, and uses designated initializers keyed by every manifest symbol.

The unit test must generate a 100-ms 440-Hz WAV in a temporary directory, pack it, assert a non-empty binary, verify 4-byte alignment and CRC, and verify that the generated index contains exactly one non-empty prompt entry.

Run:

```powershell
python -m unittest firmware.tools.tests.test_pack_prompts -v
python firmware\tools\pack_prompts.py `
  firmware\assets\prompts\manifest.json `
  firmware\assets\prompts\generated-wav `
  firmware\generated
```

Expected: Python test passes; generated binary is below 2 MiB.

- [ ] **Step 6: Run all tests and commit**

```powershell
.\tools\test-host.ps1
git add firmware
git commit -m "feat: add voice prompt asset pipeline"
```

## Task 8: Integrate state machines through hardware ports

**Files:**
- Create: `firmware/include/headset/ports.h`
- Create: `firmware/include/headset/app_controller.h`
- Create: `firmware/src/app_controller.c`
- Create: `firmware/tests/test_app_controller.c`
- Modify: `firmware/CMakeLists.txt`
- Modify: `firmware/tests/CMakeLists.txt`

- [ ] **Step 1: Define narrow hardware ports**

```c
// firmware/include/headset/ports.h
#pragma once

#include <stdbool.h>
#include <stdint.h>
#include "headset/prompt_id.h"

typedef struct {
    void (*set_source_rails)(void *context, bool enabled);
    void (*set_audio_rails)(void *context, bool enabled);
    void (*set_radio_enabled)(void *context, bool enabled);
    void (*start_seek)(void *context, bool upward);
    void (*enter_pairing)(void *context);
    void (*reset_bluetooth)(void *context);
    void (*set_audio_gains)(void *context, int32_t fm_q15,
                            int32_t bt_q15, int32_t prompt_q15);
    void (*play_prompt)(void *context, prompt_id_t prompt);
    void (*beep)(void *context, unsigned frequency_hz,
                 unsigned duration_ms);
    void *context;
} headset_ports_t;
```

- [ ] **Step 2: Write failing integration tests**

The fake ports record calls. Tests must prove:

- a short encoder press toggles FM and plays `Radio off`/`Radio on`;
- Seek+ plays `Searching next station` before calling `start_seek(upward=true)`;
- both seek buttons enter pairing and play `Pairing`;
- first boot with no BM83 bond enters pairing automatically;
- pairing timeout at 120 s plays `Pairing failed` and returns to FM;
- successful seek emits one beep and failed seek emits two low beeps;
- USB-present event disables source rails, plays `Charging` through the prompt/audio rail, then disables that rail after prompt completion;
- BM83 third timeout disables Bluetooth and plays `Bluetooth unavailable`;
- power and Radio off gestures still work after Bluetooth and FM recoverable faults.

- [ ] **Step 3: Implement `app_controller`**

```c
// firmware/include/headset/app_controller.h
#pragma once

#include <stdbool.h>
#include <stdint.h>
#include "headset/audio_policy.h"
#include "headset/fault_manager.h"
#include "headset/ports.h"
#include "headset/power_sm.h"
#include "headset/settings.h"
#include "headset/ui_gestures.h"

typedef enum {
    RUN_MODE_FM_WITH_BT_OVERLAY = 0,
    RUN_MODE_BT_ONLY,
    RUN_MODE_PAIRING,
    RUN_MODE_FM_SEEK
} running_mode_t;

typedef struct {
    headset_ports_t ports;
    power_sm_t power;
    ui_gestures_t ui;
    audio_policy_t audio;
    fault_manager_t faults;
    settings_manager_t settings;
    bool bluetooth_active;
    bool bluetooth_available;
    bool prompt_active;
    uint32_t pairing_elapsed_ms;
    running_mode_t mode;
} app_controller_t;

app_controller_t app_controller_init(headset_ports_t ports,
                                     settings_manager_t settings,
                                     bool bm83_has_bond);
void app_controller_tick(app_controller_t *app, ui_sample_t buttons,
                         bool bluetooth_audio, bool usb_present,
                         battery_status_t battery_status,
                         uint32_t elapsed_ms);
void app_controller_prompt_finished(app_controller_t *app);
void app_controller_seek_finished(app_controller_t *app, bool found);
void app_controller_bluetooth_connected(app_controller_t *app);
void app_controller_bluetooth_disconnected(app_controller_t *app);
void app_controller_bluetooth_timeout(app_controller_t *app);
void app_controller_radio_bus_error(app_controller_t *app);
```

Implement event ordering exactly as specified: system prompt first, then hardware action when the prompt is queued; audio gain output is updated every 10 ms. If `bm83_has_bond` is false after boot, enter pairing automatically. Pairing mode times out after exactly 120 s, returns to FM operation, and plays `Pairing failed`. A successful seek emits one station-found beep; a failed seek emits two low beeps and leaves the previous channel selected. Recoverable Bluetooth or FM faults must not disable the encoder power gesture or Radio off gesture.

- [ ] **Step 4: Run tests and commit**

```powershell
.\tools\test-host.ps1
git add firmware
git commit -m "feat: integrate headset application controller"
```

## Task 9: Create procurement and characterization gates

**Files:**
- Create: `docs/bringup/procurement.md`
- Modify: `docs/bringup/bench-log.md`
- Create: `docs/bringup/acceptance-matrix.md`

- [ ] **Step 1: Add the exact purchase list**

`procurement.md` must include quantity, supplier link, price, arrival status, and acceptance criteria for:

- NUCLEO-G0B1RE;
- BM83 module and breadboard breakout;
- two pairs of 40-mm 32-Ω helmet speakers from different suppliers;
- three different 6-pin magnetic pogo samples under €10 per pair;
- two different polarized 2-pin magnetic power samples;
- protected 1S Li-Po 2000–2500 mAh with 10-kΩ NTC;
- RDA5807FP parts already owned plus SOP-16 adapter;
- W25Q16JV;
- TPS63031, low-noise LDO, TLV9064, 2 × TS5A22362, TPA6130A2;
- BQ24075, USB-C receptacle, ESD array, CC resistors;
- module-side and base-side micropower Hall switches, base load switch/eFuse, and external-contact ESD parts;
- 16-Ω and 32-Ω 1-W dummy loads;
- rounded dummy housings, Dual Lock, strain-relief parts, and target-mass ballast for mechanical fit/break-away tests.

For RDA5807FP, record the commercial sourcing risk explicitly: provenance of owned parts, whether an authorized source exists, and the fact that a receiver re-selection is mandatory before any series design.

- [ ] **Step 2: Add speaker acceptance fields**

For every candidate pair record:

```text
Diameter:
Thickness:
DC resistance left/right:
Nominal impedance:
Sensitivity test condition:
Rated power:
Comfort in helmet:
Supplier/documentation:
Accepted: yes/no
```

- [ ] **Step 3: Add magnetic connector acceptance fields**

For each sample record:

```text
Pin count:
Orientation key:
Contact resistance per pin, new:
Contact resistance after 100/500/1000 cycles:
Pull-off force:
Misalignment behavior:
Water spray result:
FM reception change:
Audio noise/crosstalk:
Unit price:
Accepted: yes/no
```

- [ ] **Step 4: Add the acceptance matrix**

Create one row per requirement from spec section 11 with columns:

```text
Requirement | Test ID | Setup | Measured result | Pass/Fail | Evidence path
```

- [ ] **Step 5: Commit**

```powershell
git add docs/bringup
git commit -m "docs: add prototype procurement gates"
```

## Task 10: Create KiCad libraries and prototype interconnect project

**Files:**
- Create: `hardware/libraries/bluetooth-headset.kicad_sym`
- Create: `hardware/libraries/bluetooth-headset.pretty/`
- Create: `hardware/prototype/interconnect/bluetooth-headset-prototype.kicad_pro`
- Create: `hardware/prototype/interconnect/bluetooth-headset-prototype.kicad_sch`
- Create: `hardware/prototype/interconnect/sheets/*.kicad_sch`
- Create: `docs/bringup/nucleo-pin-map.csv`
- Create: `docs/bringup/prototype-wiring.md`

- [ ] **Step 1: Create custom module symbols**

Create symbols for:

- `NUCLEO-G0B1RE_HEADERS`;
- `BM83_BREAKOUT`;
- `MAIN_CARRIER_HEADERS`;
- `BATTERY_BOARD_HEADERS`;
- `MAGNETIC_6P_SAMPLE`;
- `MAGNETIC_2P_SAMPLE`.

Each symbol pin must have a net-oriented name, not `PIN1`:

```text
SYS, PWR_GND, LEFT, RIGHT, AUDIO_GND, FM_ANT,
I2C_SCL, I2C_SDA, BM83_TX, BM83_RX, BM83_RST, BM83_MFB,
SPI_SCK, SPI_MISO, SPI_MOSI, FLASH_CS,
PROMPT_DAC, BT_DETECT, SYS_SENSE,
FM_DUCK, BT_DUCK, SOURCE_RAIL_ENABLE, AUDIO_RAIL_ENABLE
```

- [ ] **Step 2: Record the prototype Nucleo mapping**

Use this baseline, then verify every CN position against ST UM2324 before soldering:

```csv
Signal,MCU pin,Morpho pin
I2C_SCL,PB8,CN10-3
I2C_SDA,PB9,CN10-5
BM83_TX,PC10,CN7-1
BM83_RX,PC11,CN7-2
SPI_SCK,PA5,CN10-21
SPI_MISO,PA6,CN10-22
SPI_MOSI,PA7,CN10-24
FLASH_CS,PB0,CN10-28
PROMPT_DAC,PA4,CN10-32
BT_DETECT,PA0,CN10-35
SYS_SENSE,PA1,CN10-37
ENCODER_A,PB4,CN7-31
ENCODER_B,PB5,CN7-29
ENCODER_PUSH,PC13,CN7-23
SEEK_PREVIOUS,PB1,CN10-30
SEEK_NEXT,PB2,CN10-18
RGB_R,PA8,CN10-15
RGB_G,PA9,CN10-13
RGB_B,PA10,CN10-33
MODULE_HALL,PC6,CN10-4
SOURCE_RAIL_ENABLE,PC7,CN10-2
BM83_RESET,PC8,CN10-1
BM83_MFB,PC9,CN10-8
FM_DUCK,PC0,CN7-36
BT_DUCK,PC1,CN7-38
AUDIO_RAIL_ENABLE,PC2,CN7-35
```

Any mismatch between this table and UM2324 blocks assembly until the CSV and schematic are corrected.

- [ ] **Step 3: Create the hierarchical interconnect schematic**

Root sheet contains six hierarchical sheets:

```text
power
controller
bluetooth
fm
audio
cradle
```

Use explicit net labels and add a test point symbol for every signal listed in the design spec.

- [ ] **Step 4: Run ERC**

Run:

```powershell
New-Item -ItemType Directory -Force hardware\prototype\interconnect\exports | Out-Null
kicad-cli sch erc `
  --exit-code-violations `
  -o hardware\prototype\interconnect\exports\erc.rpt `
  hardware\prototype\interconnect\bluetooth-headset-prototype.kicad_sch
```

Expected: zero errors. Intentional unconnected pins carry explicit no-connect flags.

- [ ] **Step 5: Export a wiring PDF**

```powershell
kicad-cli sch export pdf `
  -o hardware\prototype\interconnect\exports\prototype-wiring.pdf `
  hardware\prototype\interconnect\bluetooth-headset-prototype.kicad_sch
```

`prototype-wiring.md` must list every cable by source pin, destination pin, wire color, and expected voltage.

- [ ] **Step 6: Commit**

```powershell
git add hardware/libraries hardware/prototype/interconnect docs/bringup
git commit -m "hardware: add prototype interconnect schematic"
```

## Task 11: Design the large main carrier PCB

**Files:**
- Create: `hardware/prototype/main-carrier/main-carrier.kicad_pro`
- Create: `hardware/prototype/main-carrier/main-carrier.kicad_sch`
- Create: `hardware/prototype/main-carrier/main-carrier.kicad_pcb`

- [ ] **Step 1: Draw the power tree**

Use these named rails:

```text
SYS_IN: 3.0–4.4 V from battery board
+3V3_MAIN: TPS63031 output
+3V0_ANA: low-noise LDO output
AGND: analog/audio return
DGND: digital/power return
```

Join `AGND` and `DGND` at one net-tie beside TPA6130A2 input ground. Do not join them at headers or magnetic fixture.

- [ ] **Step 2: Add the exact functional blocks**

The carrier contains:

- TPS63031 and its datasheet reference passives;
- an always-on 3.3-V branch for MCU, settings storage, and module Hall sensing;
- a load-switched source rail for BM83 and FM controlled by `SOURCE_RAIL_ENABLE`;
- a separate load-switched mixer/amplifier rail controlled by `AUDIO_RAIL_ENABLE`, allowing prompts while source rails are off;
- low-noise 3.0-V analog LDO;
- W25Q16JV;
- RDA5807FP, its official application network, and a verified 32.768-kHz reference;
- TLV9064;
- 2 × TS5A22362;
- TPA6130A2;
- module-side micropower Hall sensor;
- ESD protection at every 6-pin external-contact signal, including a low-capacitance device on `FM_ANT`;
- headers for Nucleo and BM83 breakout;
- BM83 I²S expansion header and service UART/SWD test pads;
- 6-pin magnetic sample pigtail header;
- 16-Ω/32-Ω dummy-load header;
- all required test points.

- [ ] **Step 3: Implement the audio net table**

```text
BM83_LINE_L/R -> AC coupling -> BT normal/attenuated switch -> summing resistors
RDA_L/R -> AC coupling -> FM normal/attenuated switch -> summing resistors
PROMPT_DAC -> 2-pole low-pass -> equal L/R summing resistors
Summing op-amps -> TPA6130 differential input network
TPA6130 LEFT/RIGHT/AUDIO_GND -> magnetic pigtail header
BM83 L+R through 100-kΩ resistors -> ADC bias/filter -> BT_DETECT
SYS_IN -> 220-kΩ/100-kΩ divider -> SYS_SENSE
MODULE_HALL sensor -> Schmitt input -> MCU GPIO
```

Select summing resistors so prompt full scale cannot clip the op-amp at 3.0 V. Put alternate resistor values in parallel footprints for bench tuning.

- [ ] **Step 4: Lay out a debug-friendly 2-layer board**

Requirements:

- board may be up to `100 × 80 mm`;
- ground pour on both sides with via stitching;
- RDA and FMIN network at one board edge;
- TPS63031 at the opposite edge;
- BM83 breakout antenna over a board-edge keepout with no copper, battery, or enclosure metal in front of it;
- no switching nodes under RDA, BM83 analog inputs, or summing op-amps;
- headers and test points accessible with oscilloscope probes;
- four mounting holes;
- silkscreen every jumper and signal direction.

- [ ] **Step 5: Run schematic and PCB checks**

```powershell
kicad-cli sch erc --exit-code-violations `
  -o hardware\prototype\main-carrier\exports\erc.rpt `
  hardware\prototype\main-carrier\main-carrier.kicad_sch
kicad-cli pcb drc --exit-code-violations `
  -o hardware\prototype\main-carrier\exports\drc.rpt `
  hardware\prototype\main-carrier\main-carrier.kicad_pcb
```

Expected: zero errors.

- [ ] **Step 6: Export JLC manufacturing files and commit**

Export Gerbers, drills, BOM, CPL, schematic PDF, and an assembly drawing. Confirm TPA6130A2 exposed pad and polarity before ordering.

```powershell
git add hardware/prototype/main-carrier
git commit -m "hardware: add main prototype carrier"
```

## Task 12: Design and bench-test the rear battery board

**Files:**
- Create: `hardware/prototype/battery-board/battery-board.kicad_pro`
- Create: `hardware/prototype/battery-board/battery-board.kicad_sch`
- Create: `hardware/prototype/battery-board/battery-board.kicad_pcb`
- Modify: `docs/bringup/bench-log.md`

- [ ] **Step 1: Draw the BQ24075 reference circuit**

Required nets and functions:

```text
USB-C VBUS -> ESD -> input capacitor -> BQ24075 IN
CC1, CC2 -> 5.1-kΩ to GND
BAT -> protected 1S cell
TS -> actual 10-kΩ NTC divider
OUT -> SYS
CHG and PG -> LEDs plus test points
SYS -> resettable fuse/current limiter -> 2-pin magnetic pigtail
```

Set fast-charge current to approximately 1 A and document the resistor calculation directly on the schematic.

- [ ] **Step 2: Add safe magnetic output control**

For prototype:

- use a normally-off P-channel/high-side load switch;
- enable it from a micropower Hall switch when the rear connector magnet is present;
- add a resettable fuse sized below cable and connector ratings;
- add reverse-polarity protection and TVS at the pigtail.

- [ ] **Step 3: Layout for thermal measurement**

Keep copper exposed around the charger thermal pad, add temperature test point beside BQ24075, and keep the NTC connector away from charger heat.

- [ ] **Step 4: Run ERC/DRC and order two boards**

```powershell
New-Item -ItemType Directory -Force hardware\prototype\battery-board\exports | Out-Null
kicad-cli sch erc --exit-code-violations `
  -o hardware\prototype\battery-board\exports\erc.rpt `
  hardware\prototype\battery-board\battery-board.kicad_sch
kicad-cli pcb drc --exit-code-violations `
  -o hardware\prototype\battery-board\exports\drc.rpt `
  hardware\prototype\battery-board\battery-board.kicad_pcb
```

Expected: zero ERC/DRC errors. Order one assembled board and one spare.

- [ ] **Step 5: Perform staged power tests**

Record in `bench-log.md`:

1. no battery, USB present: measure SYS;
2. battery only at 4.2, 3.7, and 3.2 V: measure SYS;
3. USB plus 100-mA and 300-mA SYS loads;
4. verify SYS rises above 4.30 V with USB;
5. verify NTC cold and hot faults stop charging;
6. apply a controlled short with a current-limited electronic load/shorting fixture, verify trip current and contact voltage, remove the fault, and confirm automatic recovery;
7. log charger temperature after 30 minutes at 1 A.

- [ ] **Step 6: Commit**

```powershell
git add hardware/prototype/battery-board docs/bringup/bench-log.md
git commit -m "hardware: add rear battery prototype"
```

## Task 13: Characterize magnetic connectors and create fixture PCB

**Files:**
- Create: `hardware/prototype/connector-fixtures/connector-fixtures.kicad_pro`
- Create: `hardware/prototype/connector-fixtures/connector-fixtures.kicad_sch`
- Create: `hardware/prototype/connector-fixtures/connector-fixtures.kicad_pcb`
- Modify: `hardware/libraries/bluetooth-headset.pretty/`
- Modify: `docs/bringup/procurement.md`
- Modify: `docs/bringup/bench-log.md`
- Create: `docs/bringup/mechanical-fixture.md`

- [ ] **Step 1: Measure physical samples**

For each 6-pin and 2-pin sample record:

- pad pitch;
- pad diameter;
- connector body dimensions;
- magnet polarity/orientation;
- spring travel;
- cable conductor colors;
- initial contact resistance.

- [ ] **Step 2: Select one 6-pin and one 2-pin sample**

Reject any sample that:

- can mate in the wrong orientation;
- exposes live power contacts without recess;
- has contact resistance above 100 mΩ;
- disconnects under normal control operation;
- costs more than €10 per pair.

- [ ] **Step 3: Create measured footprints**

Footprint names must include vendor/listing and measurement date, for example:

```text
MagPogo_6P_<vendor>_<pitch>_202607
MagPogo_2P_<vendor>_<pitch>_202607
```

Add courtyard, polarity mark, pin 1 mark, and mechanical keepout.

- [ ] **Step 4: Build a reversible test fixture**

The fixture routes every contact through a bypassable 0.1-Ω Kelvin measurement option and exposes:

```text
6P: SYS, PWR_GND, LEFT, RIGHT, AUDIO_GND, FM_ANT
2P: SYS, GND
```

The 6-pin base half must also contain the real base-side Hall sensor, high-side load switch/eFuse, and ESD network. With no mating magnet, exposed `SYS` must remain below 50 mV; with the module present, the fixture must deliver the rated load without oscillation. The module half exposes its Hall output so detach timing can be measured before contact separation.

- [ ] **Step 5: Build target-mass mechanical dummies**

Document in `mechanical-fixture.md`:

- a rounded `55 × 35 × 15 mm` side-module dummy with the chosen 6-pin connector and target-mass ballast;
- a rounded rear-pack dummy with the chosen 2-pin connector, Dual Lock area, and controlled break-away tether;
- speaker, antenna, and power harness routing with removable adhesive anchors and strain relief;
- a no-drill/no-EPS-removal installation checklist.

Use these dummies for fit, pull-off, snag, ear-pressure, and connector spray tests; do not mount the oversized Nucleo/carrier assembly on the helmet.

- [ ] **Step 6: Run 1000-cycle, short, and spray tests**

Measure contact resistance at 0, 100, 500, and 1000 cycles. Pass requires every contact to remain at or below 150 mΩ and to increase by no more than 50 mΩ from its initial value. Verify short-circuit trip and safe recovery on both 6-pin and 2-pin interfaces. Then run an IP65-style spray test from a current-limited SELV supply while carrying a 100-mA load. Record photos and measurements in `bench-log.md`.

- [ ] **Step 7: Commit**

```powershell
git add hardware/prototype/connector-fixtures docs/bringup
git commit -m "hardware: qualify magnetic connectors"
```

## Task 14: Generate the STM32 target project and pin configuration

**Files:**
- Create: `firmware/target/nucleo_g0b1re/headset-prototype.ioc`
- Create: `firmware/target/nucleo_g0b1re/CMakeLists.txt`
- Create: `cmake/arm-none-eabi-gcc.cmake`
- Create/Generate: `firmware/target/nucleo_g0b1re/Core/`
- Create/Generate: `firmware/target/nucleo_g0b1re/Drivers/`
- Create: `firmware/target/nucleo_g0b1re/platform_stm32.c`
- Create: `firmware/target/nucleo_g0b1re/platform_stm32.h`
- Create: `tools/build-target.ps1`

- [ ] **Step 1: Configure CubeMX**

Create a NUCLEO-G0B1RE project with:

```text
I2C1: PB8/PB9, 400 kHz
USART3: PC10/PC11, 115200 8N1
SPI1: PA5/PA6/PA7, software CS PB0
DAC1_OUT1: PA4, timer-triggered, DMA
ADC1: PA0 BT envelope, PA1 SYS sense, internal temperature, DMA scan
TIM3 encoder: PB4/PB5
TIM1 PWM: PA8/PA9/PA10 RGB
GPIO inputs: PC13, PB1, PB2, PC6
GPIO outputs: PC7, PC8, PC9, PC0, PC1, PC2
IWDG enabled
BOR option-byte level selected and documented
SysTick 1 ms
```

Generate CMake-compatible STM32Cube HAL sources.
Before generating, compare every alternate-function assignment against the STM32G0B1 datasheet and every Morpho position against UM2324. After flashing, read back the option bytes with STM32CubeProgrammer and record the BOR level in `bench-log.md`.

- [ ] **Step 2: Add the ARM toolchain file**

```cmake
# cmake/arm-none-eabi-gcc.cmake
set(CMAKE_SYSTEM_NAME Generic)
set(CMAKE_SYSTEM_PROCESSOR arm)
set(CMAKE_C_COMPILER arm-none-eabi-gcc)
set(CMAKE_ASM_COMPILER arm-none-eabi-gcc)
set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)

set(MCU_FLAGS "-mcpu=cortex-m0plus -mthumb")
set(CMAKE_C_FLAGS_INIT "${MCU_FLAGS} -ffunction-sections -fdata-sections")
set(CMAKE_EXE_LINKER_FLAGS_INIT "${MCU_FLAGS} -Wl,--gc-sections")
```

- [ ] **Step 3: Link `headset_core` into the target**

The target CMake file must compile Cube HAL, `platform_stm32.c`, and link the same portable `headset_core` used by host tests.

- [ ] **Step 4: Implement platform ports**

`platform_stm32.c` must implement every function in `headset_ports_t` using HAL calls. No application policy belongs in this file.

Reserve eight linker-protected internal-flash erase pages for settings. Implement the `settings_storage_t` callbacks with page erase, aligned programming, read-back verification, and no mass erase. Add a target power-interruption test that cuts power during a write and verifies the previous record still loads.

- [ ] **Step 5: Add target build script**

```powershell
# tools/build-target.ps1
$ErrorActionPreference = 'Stop'
$root = Split-Path -Parent $PSScriptRoot

cmake -S "$root\firmware\target\nucleo_g0b1re" `
      -B "$root\build\nucleo" `
      -G Ninja `
      -DCMAKE_TOOLCHAIN_FILE="$root\cmake\arm-none-eabi-gcc.cmake"
cmake --build "$root\build\nucleo"
```

- [ ] **Step 6: Build and flash a heartbeat image**

Run:

```powershell
.\tools\build-target.ps1
STM32_Programmer_CLI -c port=SWD `
  -w build\nucleo\headset-prototype.elf -v -rst
```

Expected: RGB LED blinks once per second and watchdog does not reset.

- [ ] **Step 7: Commit**

```powershell
git add cmake firmware/target tools/build-target.ps1
git commit -m "firmware: add STM32G0B1 target"
```

## Task 15: Implement W25Q16 and prompt playback on hardware

**Files:**
- Create: `firmware/include/headset/w25q16.h`
- Create: `firmware/src/w25q16.c`
- Create: `firmware/include/headset/prompt_player.h`
- Create: `firmware/src/prompt_player.c`
- Create: `firmware/tests/test_w25q16.c`
- Create: `firmware/tests/test_prompt_player.c`
- Modify: `firmware/CMakeLists.txt`
- Modify: `firmware/tests/CMakeLists.txt`
- Modify: `firmware/target/nucleo_g0b1re/platform_stm32.c`

- [ ] **Step 1: Write fake-SPI tests for JEDEC ID and reads**

The test must assert these opcodes:

```text
0x9F Read JEDEC ID
0x03 Read data
0x06 Write enable
0x02 Page program
0x20 4-KiB sector erase
0xB9 Deep power down
0xAB Release power down
```

- [ ] **Step 2: Implement transport-injected W25Q16 driver**

The driver receives callbacks for chip-select and SPI transfer. It must reject any JEDEC ID other than Winbond manufacturer `0xEF` and expected capacity `0x15`.

- [ ] **Step 3: Implement prompt streaming**

`prompt_player` must:

- read prompt metadata from `prompt_index.h`;
- validate each clip's encoded CRC before marking it playable;
- stream 128-byte chunks from W25Q16;
- decode IMA ADPCM;
- fill a double DAC DMA buffer;
- call `app_controller_prompt_finished` after the last sample;
- generate the station-found beep in firmware without reading flash;
- emit a distinct three-tone fallback code instead of attempting playback when JEDEC validation, bounds validation, or clip CRC validation fails.

`test_prompt_player.c` must cover a valid clip, truncated metadata, CRC mismatch, flash read failure, DMA half-buffer refill, final callback exactly once, and the flash-independent fallback tone path.

- [ ] **Step 4: Program `prompt_image.bin`**

Add a temporary SWD/firmware command that erases the needed W25Q sectors, writes the image, reads it back, and verifies CRC.

- [ ] **Step 5: Bench test the DAC path**

Verify with oscilloscope:

- 16-kHz sample timing;
- no buffer underruns;
- prompt peak remains within mixer headroom;
- fallback beep works with flash disconnected.

- [ ] **Step 6: Run tests and commit**

```powershell
.\tools\test-host.ps1
git add firmware
git commit -m "feat: add prompt flash playback"
```

## Task 16: Implement RDA5807 and TPA6130 drivers

**Files:**
- Create: `firmware/include/headset/rda5807.h`
- Create: `firmware/src/rda5807.c`
- Create: `firmware/tests/test_rda5807.c`
- Create: `firmware/include/headset/tpa6130.h`
- Create: `firmware/src/tpa6130.c`
- Create: `firmware/tests/test_tpa6130.c`
- Create: `docs/bringup/reference-registers.md`

- [ ] **Step 1: Freeze official register sources**

Record in `reference-registers.md` the official document title, revision/date, source URL, and the exact table/page used for every implemented RDA5807FP and TPA6130A2 address or bit mask. Include the local PDF SHA-256 but do not commit vendor PDFs. If the original RDA5807FP 23-page manual, TPA6130A2 datasheet, and selected package revisions cannot be obtained, block this task rather than copying constants from a blog or library.

- [ ] **Step 2: Write RDA register tests**

Tests must verify:

- 7-bit I²C address `0x11`;
- Europe band and 100-kHz spacing;
- 50-µs Europe de-emphasis;
- the documented 32.768-kHz reference-clock configuration;
- seek-up and seek-down set the correct direction bit;
- STC completes the operation;
- seek-fail returns the previous channel;
- volume is clamped to `0..15`.

- [ ] **Step 3: Implement only required RDA operations**

```c
bool rda5807_init(rda5807_t *radio);
bool rda5807_set_enabled(rda5807_t *radio, bool enabled);
bool rda5807_set_volume(rda5807_t *radio, uint8_t volume);
bool rda5807_start_seek(rda5807_t *radio, bool upward);
rda_seek_result_t rda5807_poll_seek(rda5807_t *radio);
uint16_t rda5807_current_channel(const rda5807_t *radio);
```

Do not implement RDS parsing in Phase 1.

- [ ] **Step 4: Write TPA register tests**

Tests must verify:

- 7-bit I²C address `0x60` (`1100000b`);
- control register `0x01`: `HP_EN_L`, `HP_EN_R`, stereo mode, reserved bits kept zero, and `SWS`;
- volume/mute register `0x02`: `Mute_L`, `Mute_R`, and common `Volume[5:0]`;
- no write is issued to reserved/RFT registers `0x05..0x08`;
- user volume never exceeds the firmware safety cap.

- [ ] **Step 5: Implement TPA operations**

```c
bool tpa6130_init(tpa6130_t *amp);
bool tpa6130_set_enabled(tpa6130_t *amp, bool enabled);
bool tpa6130_set_muted(tpa6130_t *amp, bool muted);
bool tpa6130_set_volume(tpa6130_t *amp, uint8_t step);
```

Power-up order must be: hardware rail → 10-ms delay → clear `SWS` in register `0x01` → enable both channels in register `0x01` → set capped volume and clear both mute bits in register `0x02`. Power-down reverses that order. Base these constants on TI datasheet revision SLOS488F or a later official revision recorded in `reference-registers.md`.

- [ ] **Step 6: Bench test FM and amplifier separately**

FM:

- connect a 75-cm wire antenna;
- verify seek across 87.5–108 MHz;
- log stations and RSSI/status;
- compare with a known radio in the same location.

Amplifier:

- start with 32-Ω dummy loads;
- verify mute and volume;
- repeat with 16-Ω loads;
- inspect output for oscillation, clipping, and pop.

- [ ] **Step 7: Run tests and commit**

```powershell
.\tools\test-host.ps1
git add firmware docs/bringup/bench-log.md docs/bringup/reference-registers.md
git commit -m "feat: add FM and headphone amplifier drivers"
```

## Task 17: Implement the BM83 host protocol subset

**Files:**
- Create: `firmware/include/headset/bm83.h`
- Create: `firmware/src/bm83.c`
- Create: `firmware/tests/test_bm83.c`
- Modify: `firmware/target/nucleo_g0b1re/platform_stm32.c`
- Modify: `docs/bringup/procurement.md`
- Modify: `docs/bringup/reference-registers.md`

- [ ] **Step 1: Archive the exact official protocol revision**

Download the BM83 Audio UART Command Set shipped with the selected BM83 firmware. Record document revision and module firmware revision in `docs/bringup/procurement.md`, and record the opcode/event table pages plus local PDF SHA-256 in `reference-registers.md`. Do not code against an undocumented web summary.

- [ ] **Step 2: Write frame parser tests from official examples**

Cover:

- valid frame;
- bad checksum;
- partial UART frame;
- connected event;
- disconnected event;
- A2DP stream start/suspend;
- pairing success/failure;
- command timeout;
- first-boot no-bond status;
- 120-s pairing timeout;
- reconnect/autoconnect status for the last bonded phone.

- [ ] **Step 3: Implement only the required commands/events**

```c
bool bm83_init(bm83_t *bm83);
bool bm83_enter_pairing(bm83_t *bm83);
bool bm83_reset(bm83_t *bm83);
void bm83_feed_rx(bm83_t *bm83, const uint8_t *data, unsigned length);
bool bm83_next_event(bm83_t *bm83, bm83_event_t *event);
void bm83_tick(bm83_t *bm83, uint32_t elapsed_ms);
```

Required events:

```text
CONNECTED
DISCONNECTED
PAIRING_STARTED
PAIRING_SUCCEEDED
PAIRING_FAILED
A2DP_STARTED
A2DP_SUSPENDED
COMMAND_TIMEOUT
```

Actual ducking still uses ADC envelope; A2DP events are status only.
Configure and verify BM83's documented last-device reconnect behavior rather than inventing a private reconnect frame. Store all opcode/event constants in `bm83.c` with adjacent citations to the exact official protocol section recorded in `reference-registers.md`.

- [ ] **Step 4: Integrate UART DMA**

Use circular RX DMA plus idle-line detection. Feed received bytes into `bm83_feed_rx`; never parse frames inside the UART ISR.

- [ ] **Step 5: Verify pairing and reconnect**

Record:

- first boot enters pairing;
- hold both seek buttons re-enters pairing;
- successful connection plays `Connected`;
- disconnect plays `Disconnected` and FM continues;
- reconnect to last phone takes ≤5 s under normal conditions.

- [ ] **Step 6: Run tests and commit**

```powershell
.\tools\test-host.ps1
git add firmware docs/bringup/bench-log.md docs/bringup/procurement.md docs/bringup/reference-registers.md
git commit -m "feat: add BM83 host integration"
```

## Task 18: Integrate ADC envelope detection, analog switches, UI, and charging lock

**Files:**
- Create: `firmware/include/headset/battery_monitor.h`
- Create: `firmware/src/battery_monitor.c`
- Create: `firmware/tests/test_battery_monitor.c`
- Modify: `firmware/CMakeLists.txt`
- Modify: `firmware/tests/CMakeLists.txt`
- Modify: `firmware/target/nucleo_g0b1re/platform_stm32.c`
- Modify: `firmware/src/app_controller.c`
- Modify: `firmware/tests/test_app_controller.c`
- Modify: `docs/bringup/bench-log.md`

- [ ] **Step 1: Add BT envelope detection**

Sample `BT_DETECT` at 4 kHz. For each 10-ms window:

```text
envelope = mean(abs(sample - bias))
active if envelope > threshold for 20 ms
inactive if envelope < lower_threshold for 300 ms
```

Use separate on/off thresholds to avoid chatter.
Calibrate both thresholds from recorded silence/noise-floor samples and real navigation prompts at minimum expected phone volume. Keep the raw measurements and selected margins in `bench-log.md`; do not copy a threshold from another BM83 board.

- [ ] **Step 2: Map Q15 gain targets to hardware**

The TPA6130A2 volume is common to all sources, so it must represent user volume/global mute only and must not be used as a source-specific ducking ramp.

Implement the source-specific mapping this way:

- calibrate an RDA volume-step lookup table in dB with the selected carrier;
- ramp RDA volume steps over at most 100 ms to the measured 15–18-dB duck target;
- release RDA volume over 1.2–1.8 s, spreading discrete steps across the interval;
- use `FM_DUCK` only for the deeper prompt attenuation, switching while RDA volume is at its quiet endpoint;
- use `BT_DUCK` only at a detected BT zero crossing or while BT is inactive;
- keep prompt DAC full scale within measured mixer headroom;
- never toggle either analog switch and change TPA volume in the same 10-ms tick.

Add fake-port tests that prove FM release takes 1.2–1.8 s, TPA user volume does not move during source ducking, and switch transitions occur only in the safe conditions above.

- [ ] **Step 3: Add SYS charging detection**

ADC divider conversion must enter USB-present after:

```text
SYS >= 4.30 V for 200 ms
```

and leave after:

```text
SYS < 4.24 V for 1000 ms
```

On entry: disable `SOURCE_RAIL_ENABLE`, queue `Charging`, flush settings, and keep only `AUDIO_RAIL_ENABLE` plus the always-on MCU/flash path powered. After the prompt-finished callback: mute TPA, assert software shutdown, and disable `AUDIO_RAIL_ENABLE`. On exit: remain OFF.

- [ ] **Step 4: Add calibrated low-battery monitoring**

```c
#include "headset/battery_status.h"

typedef struct {
    uint16_t warn_mv_at_20c;
    uint16_t shutdown_mv_at_20c;
    uint16_t warn_mv_at_minus10c;
    uint16_t shutdown_mv_at_minus10c;
} battery_calibration_t;
```

Characterize the selected cell under the prototype load at +20 °C and −10 °C, then store those four measured thresholds in target configuration rather than hard-coding generic Li-Po values. Use the calibrated STM32 internal-temperature channel as an ambient proxy only after measuring its offset from the rear pack during battery operation; add a conservative margin for the worst observed difference. `battery_monitor` must use a 2-s moving average, linearly interpolate thresholds by temperature, require 5 s continuously below a threshold, apply 100-mV warning hysteresis, emit `BATTERY_WARN` once near 15% remaining, and latch `BATTERY_SHUTDOWN` before pack protection cutoff. Suspend battery-SOC decisions while USB-present is asserted. Host tests use a synthetic calibration table and cover noise, hysteresis, cold interpolation, one-shot warning, invalid-temperature conservative fallback, USB suspension, and latched shutdown.

- [ ] **Step 5: Add Hall detach sequencing**

On module Hall deassertion:

1. mute TPA immediately;
2. assert TPA hardware shutdown;
3. drive both duck switches to maximum attenuation;
4. disable source and audio rails;
5. allow external cradle power to disappear.

Measure Hall-to-contact timing with the connector fixture. Firmware shutdown must complete before `SYS` or any audio contact opens; if the mechanical lead time is insufficient, move the magnet/Hall geometry rather than adding a software delay.

- [ ] **Step 6: Verify every user gesture on hardware**

Test encoder rotation/push, both seek buttons, RGB states, voice prompts, pairing, FM toggle, seek, and power hold while wearing gloves.

- [ ] **Step 7: Commit**

```powershell
git add firmware docs/bringup/bench-log.md
git commit -m "feat: integrate prototype controls and audio policy"
```

## Task 19: Execute staged system bring-up

**Files:**
- Modify: `docs/bringup/prototype-wiring.md`
- Modify: `docs/bringup/bench-log.md`
- Modify: `docs/bringup/acceptance-matrix.md`

- [ ] **Step 1: Power-only stage**

Connect battery board to main carrier without Nucleo, BM83, RDA, or speakers. Verify SYS, 3.3 V, 3.0 V, current limit, USB transition, 6-pin base-contact power-off behavior when detached, both magnetic short protections, and no overheated parts.

- [ ] **Step 2: MCU and prompts stage**

Install Nucleo and W25Q. Verify buttons, RGB, prompt DAC, settings persistence, watchdog, charging lock, and Hall inputs.

- [ ] **Step 3: Amplifier stage**

Install mixer and TPA. Use dummy loads before real speakers. Verify volume cap, mute, output DC, pop, thermal behavior, and 16/32-Ω stability.

- [ ] **Step 4: FM stage**

Install RDA and antenna. Run seek and interference tests with BM83 and buck-boost still disabled, then enable each noise source one at a time.

- [ ] **Step 5: Bluetooth stage**

Install BM83 breakout. Verify pairing, reconnect, navigation playback, disconnect fallback, and UART fault recovery.

- [ ] **Step 6: Full audio-priority stage**

Measure:

- duck attack;
- release time;
- prompt priority;
- clipping;
- station-found beep;
- no audible pop on power, Radio on/off, seek, charging entry/exit, and detach.

- [ ] **Step 7: Helmet harness stage**

Install accepted speakers and magnetic connectors on a removable test harness before putting anything in a helmet. Verify polarity, channel assignment, FM antenna continuity, strain relief, and power contact sequencing. Put only the target-mass side/rear dummies from `mechanical-fixture.md` on the helmet; keep the oversized electronics mule securely off-helmet.

- [ ] **Step 8: Mechanical and environmental stage**

With the helmet unoccupied, perform pull-off/snare release, vibration, and IP65-style spray tests. Then perform a stationary fit test with the wearer to verify no EPS modification and no ear pressure. A road test may occur only after all wiring is enclosed, fused, strain-relieved, and unable to snag; use a controlled low-speed environment and document the test setup. Verify Bluetooth with the phone in a jacket pocket and FM reception with the final harness antenna routing.

- [ ] **Step 9: Isolated runtime stage**

Disconnect ST-LINK USB and any Nucleo debug-power path, power only from the rear pack, and log SYS/current without bench-supply assistance. Run FM playback with Bluetooth connected and inject four prompts per hour until controlled shutdown. Record usable capacity, average current, and runtime.

- [ ] **Step 10: Commit evidence**

```powershell
git add docs/bringup
git commit -m "test: record modular prototype bring-up"
```

## Task 20: Run final Phase 1 acceptance and close the prototype

**Files:**
- Modify: `docs/bringup/acceptance-matrix.md`
- Modify: `docs/bringup/bench-log.md`
- Create: `docs/bringup/prototype-result.md`
- Create: `tools/validate-hardware.ps1`

- [ ] **Step 1: Add automated repository validation**

```powershell
# tools/validate-hardware.ps1
$ErrorActionPreference = 'Stop'
$root = Split-Path -Parent $PSScriptRoot

& "$root\tools\test-host.ps1"
& "$root\tools\build-target.ps1"

$schematics = Get-ChildItem "$root\hardware\prototype" -Recurse -Filter *.kicad_sch |
    Where-Object { $_.Name -notmatch 'autosave' }

foreach ($schematic in $schematics) {
    $report = Join-Path $schematic.DirectoryName 'exports\erc.rpt'
    New-Item -ItemType Directory -Force -Path (Split-Path $report) | Out-Null
    kicad-cli sch erc --exit-code-violations -o $report $schematic.FullName
}

$boards = Get-ChildItem "$root\hardware\prototype" -Recurse -Filter *.kicad_pcb
foreach ($board in $boards) {
    $report = Join-Path $board.DirectoryName 'exports\drc.rpt'
    New-Item -ItemType Directory -Force -Path (Split-Path $report) | Out-Null
    kicad-cli pcb drc --exit-code-violations -o $report $board.FullName
}
```

- [ ] **Step 2: Complete all acceptance measurements**

Required final results:

```text
Runtime >= 12 h
Duck attack <= 100 ms
FM release 1.2–1.8 s
Prompts intelligible over both sources with no clipping
Reconnect <= 5 s
FM 87.5–108 MHz seek works
Bluetooth stable with phone in jacket pocket
No audible DC/DC or Bluetooth interference
No audible power/radio/seek/charging/detach pop
16-Ω and 32-Ω loads stable
Battery-only and USB-present SYS modes pass
Charge blocked below 0 °C
Operation at -10 °C
Low-battery warning occurs near 15% and shutdown precedes pack cutoff
Both magnetic short protections trip and recover safely
1000 magnetic cycles pass
IP65 spray pass
Vibration/road test pass
Cable strain relief pass
Main and battery dummies break away safely
No EPS modification or ear pressure point
```

- [ ] **Step 3: Write the prototype result**

`prototype-result.md` must include:

- exact hardware revisions;
- firmware commit;
- accepted speaker and connector SKUs;
- measured power budget;
- runtime;
- failed tests and corrective actions;
- any Phase-1 mechanical limitations that must be re-tested on the integrated PCB;
- explicit `GO` or `NO-GO` for integrated PCB design.

- [ ] **Step 4: Run full validation**

Run:

```powershell
.\tools\validate-hardware.ps1
```

Expected: all host tests pass, target builds, and every ERC/DRC report has zero errors.

- [ ] **Step 5: Commit**

```powershell
git add docs/bringup tools/validate-hardware.ps1
git commit -m "test: complete modular prototype validation"
```

- [ ] **Step 6: Stop before product PCB work**

Do not start compact PCB layout. If `prototype-result.md` is `GO`, write and approve the next design spec for the integrated main, battery, and cradle PCBs.
