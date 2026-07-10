# Bluetooth-мотогарнитура с FM-радио — дизайн V1

**Дата:** 2026-07-10  
**Статус:** согласованный дизайн перед планированием реализации

## 1. Цель

Спроектировать в KiCad 9 автономную мотогарнитуру, где:

- FM-радио является основным музыкальным источником;
- Bluetooth A2DP используется для голосовой навигации и других звуков телефона;
- Bluetooth-звук автоматически приглушает FM;
- устройство управляется в перчатках без дисплея и мобильного приложения;
- все основные действия подтверждаются английскими голосовыми подсказками;
- сначала собирается модульный прототип по KiCad-схеме, затем проектируется интегрированная PCB.

V1 не включает микрофон, телефонные звонки, intercom и активное шумоподавление.

## 2. Физическая архитектура

Система состоит из трёх частей.

### 2.1. Боковой аудиомодуль

Съёмный блок на боковой части шлема содержит:

- BM83 Bluetooth-аудиомодуль;
- STM32G0B1;
- RDA5807FP;
- память голосовых подсказок;
- analog mixer и ducking;
- headphone amplifier;
- encoder, две кнопки и RGB LED.

Целевой габарит после размещения компонентов — примерно `55 × 35 × 15 мм`. Итоговый контур определяется реальной компоновкой PCB и механикой органов управления.

### 2.2. Задний аккумуляторный блок

Отдельный блок на задней части шлема содержит:

- защищённый 1S Li-ion/Li-Po аккумулятор `2000–2500 мА·ч`;
- USB-C;
- power-path charger;
- NTC аккумулятора;
- защиту от короткого замыкания и переразряда;
- charge-status LED.

Корпус крепится Velcro/Dual Lock без сверления шлема. Он должен иметь округлую форму и контролируемо отделяться при ударе или зацепе. Блок можно снять для зарядки либо заряжать на шлеме, когда шлем не используется.

### 2.3. Helmet harness и cradle

Внутри шлема прокладываются:

- двухпроводная линия питания от заднего battery pack к боковой базе;
- Left, Right и отдельный audio return к динамикам;
- отдельный FM-антенный провод длиной порядка 70–80 см.

Нельзя сверлить оболочку шлема или удалять ударопоглощающий EPS.

Боковой модуль соединяется с базой через недорогой **6-pin magnetic pogo connector**:

1. `SYS`
2. `PWR_GND`
3. `LEFT`
4. `RIGHT`
5. `AUDIO_GND`
6. `FM_ANT`

Power ground и audio ground разделены на контактах и соединяются в одной контролируемой star-point области PCB.

Магнитный узел должен иметь механически однозначную ориентацию. На базе и в основном модуле используются Hall sensors:

- base-side Hall sensor управляет load switch, поэтому открытый `SYS` contact обесточен без установленного модуля;
- module-side Hall sensor позволяет заранее mute/shutdown amplifier перед механическим размыканием.

Задний аккумулятор соединяется с helmet harness через поляризованный **2-pin magnetic connector** (`SYS`, `GND`) с Hall-controlled output и eFuse/current limit.

Точные модели обоих magnetic connectors выбираются только после покупки образцов и проверки размеров, удержания, сопротивления контактов, ресурса и влагостойкости. Целевая цена прототипного комплекта — менее €10 за пару; промышленный коннектор стоимостью десятки евро не используется.

## 3. Динамики

Старые 80-мм драйверы из наушников исключены: их выводы неизвестны, один тонкий voice-coil lead повреждён, а размер и акустическое оформление непригодны для безопасной установки в шлем.

Базовые требования к новым динамикам:

- диаметр 40 мм;
- nominal impedance 32 Ω;
- допустимый диапазон для усилителя 16–32 Ω;
- толщина не более 9 мм;
- высокая sensitivity с опубликованной методикой измерения;
- документированный производитель и стабильный канал поставки.

45-мм динамики допускаются только после проверки ниш конкретного шлема. До выбора серийного драйвера amplifier проверяется на 16 Ω и 32 Ω dummy loads.

## 4. Аудиоисточники и приоритеты

В системе три источника.

### 4.1. System voice prompts

Высший приоритет. Английские фразы записываются заранее и хранятся как IMA ADPCM во внешней SPI Flash. Runtime TTS не используется.

Минимальный набор:

- `Power on`
- `Power off`
- `Charging`
- `Pairing`
- `Connected`
- `Disconnected`
- `Pairing failed`
- `Bluetooth unavailable`
- `Radio on`
- `Radio off`
- `Searching next station`
- `Searching previous station`
- `Radio error`
- `Battery low`

Успешный FM seek подтверждается коротким beep. Название и частота станции в прототипе не произносятся.

### 4.2. Bluetooth

BM83 работает как A2DP sink. Один телефон активен одновременно; модуль может помнить несколько устройств и автоматически подключается к последнему.

Устройство не различает навигацию, уведомления и музыку телефона: любой фактический Bluetooth audio signal имеет одинаковый приоритет и приглушает FM.

### 4.3. FM

RDA5807FP используется в прототипе:

- диапазон `87,5–108 МГц`;
- Europe de-emphasis `50 мкс`;
- seek вперёд и назад;
- отдельный FMIN antenna conductor;
- stereo analog output;
- I²C control;
- 32,768 кГц reference clock.

RDA5807FP умеет RDS PS, но V1 не озвучивает название станции. Перед коммерческой серией FM receiver выбирается заново после проверки active lifecycle и авторизованного канала поставки.

### 4.4. Приоритет

1. System prompt
2. Bluetooth audio
3. FM

Когда активен system prompt, FM значительно приглушается, а Bluetooth ослабляется так, чтобы prompt оставался разборчивым без clipping.

Когда обнаружен Bluetooth audio:

- FM attenuation: `15–18 дБ`;
- attack: не более `100 мс`;
- release: `1,5 с ± 0,3 с`;
- возврат FM выполняется плавным gain ramp.

## 5. Базовые компоненты

### 5.1. MCU и prompt storage

- `STM32G0B1CBT6`, LQFP-48;
- `W25Q16JV` или совместимая 16-Mbit SPI NOR;
- DAC playback 16 кГц;
- RC reconstruction filter;
- SWD и service UART test pads.

STM32 управляет state machines, UI, FM, BM83, volume, prompts, charging detection и diagnostics.

### 5.2. Bluetooth

- `Microchip BM83`;
- UART host control;
- analog stereo output в mixer;
- I²S выведен на внутренние expansion pads для будущего ANC;
- antenna keepout у края PCB.

### 5.3. Mixer и ducking

- `TLV9064` для virtual ground, L/R summing и prompt filtering;
- `2 × TS5A22362` для normal/attenuated FM и Bluetooth paths;
- Bluetooth activity определяется STM32 ADC по реальной амплитуде analog output, а не только по A2DP connection state.

### 5.4. Headphone amplifier

- `TPA6130A2`;
- common-ground, capless stereo output;
- I²C volume;
- нагрузка 16–32 Ω;
- firmware maximum-volume cap.

### 5.5. Main-module power

На magnetic cradle приходит `SYS = 3,0–4,4 В`.

Main module использует:

- wide-input 3,3-V buck-boost класса `TPS63031`;
- отдельный low-noise LDO для RDA5807FP и analog path;
- switched rails для BM83, FM, mixer и amplifier;
- always-on low-power rail для STM32, Hall sensor и settings storage.

### 5.6. Rear battery power-path

Baseline charger — `BQ24075`:

- USB-C 5 В;
- charge current около 1 А;
- power-path;
- battery NTC;
- `SYS ≈ VBAT` без USB;
- `SYS ≈ 4,4 В` при подключённом USB.

Шина SYS/GND остаётся физически подключённой во время зарядки. Main module измеряет SYS через ADC divider:

- при `SYS ≥ 4,30 В` в течение 200 мс переходит в `CHARGING_LOCK` и произносит `Charging`;
- сохраняет состояние;
- выключает BM83, FM, mixer и amplifier;
- STM32 остаётся под питанием;
- после падения `SYS < 4,24 В` в течение 1 с устройство остаётся в OFF/standby до long press.

USB-C содержит CC1/CC2 sink resistors и ESD protection. Зарядка блокируется NTC ниже 0 °C, хотя работа гарнитуры должна сохраняться до −10 °C.

### 5.7. Предварительный power budget

Ожидаемый средний ток main module:

- BM83: 20–40 мА;
- RDA5807FP: до 20 мА;
- STM32, Flash, mixer и switches: 8–15 мА;
- headphone amplifier: примерно 10–40 мА в зависимости от громкости;
- conversion losses и резерв: 10–20 мА.

Проектный диапазон — примерно 70–120 мА. При 2000–2500 мА·ч и 80% usable capacity это даёт запас для требования 12 часов. Расчёт не заменяет runtime test на реальных динамиках и громкости.

## 6. Управление

### Encoder

- rotate — общая громкость;
- short press — `Radio on` / `Radio off`;
- hold 2 s — power on/off.

### Seek buttons

- Seek− — `Searching previous station`;
- Seek+ — `Searching next station`;
- hold Seek− + Seek+ 3 s — pairing mode.

### Bluetooth startup

- первый запуск без bond — автоматический pairing;
- обычный запуск — reconnect к последнему телефону;
- pairing timeout — 120 с.

### Индикация

- один маломощный RGB LED на main module;
- отдельный charge LED на battery pack;
- основные события подтверждаются speech/beep, поэтому смотреть на LED во время движения не требуется.

## 7. State machines

### Power states

- `OFF_STANDBY`
- `BOOT`
- `RUNNING`
- `CHARGING_LOCK`
- `SAFE_SHUTDOWN`

### Running modes

- `FM_WITH_BT_OVERLAY` — default;
- `BT_ONLY`;
- `PAIRING`;
- `FM_SEEK`.

Settings сохраняются через CRC-protected wear-leveled journal:

- запись выполняется через 2 с после последнего изменения;
- controlled shutdown и переход в `CHARGING_LOCK` принудительно завершают pending write;
- внезапное снятие battery pack или main module может потерять только последние 2 с изменений, но не должно повреждать предыдущую запись;
- pairing metadata хранится BM83.

## 8. Fault handling

### Bluetooth

- disconnect → `Disconnected`, FM продолжает работать;
- отсутствие ответа BM83 → до двух hardware resets;
- после двух неудач → `Bluetooth unavailable`, FM-only.

### FM

- seek failure → два низких beep, возврат на предыдущую частоту;
- RDA I²C failure → `Radio error`, radio off, BT-only.

### Power

- low battery определяется по усреднённому SYS voltage с debounce и hysteresis;
- `Battery low` примерно при 15% остатка;
- soft shutdown выполняется до pack-protection cutoff;
- напряжения калибруются по выбранной cell при +20 °C и −10 °C.

### Magnetic detach

- Hall transition немедленно mute-ит output и переводит TPA6130A2 в shutdown;
- exposed power contacts базы обесточиваются load switch;
- все внешние контакты имеют ESD protection.

### Firmware

- independent watchdog;
- brownout-safe startup;
- bounded retries;
- invalid voice-clip CRC → audible fallback tone code;
- Power и Radio off остаются доступными после recoverable faults.

## 9. KiCad 9 structure

Создаются отдельные схемы/платы:

1. **Prototype interconnect schematic** — все dev boards, adapters, провода, земли и test points.
2. **Main audio PCB** — ориентировочно 4 слоя.
3. **Rear battery/charger PCB**.
4. **Helmet cradle/interconnect PCB** — magnetic contacts, Hall sensors, load switch, eFuse и ESD.

Main schematic делится на hierarchical sheets:

- power input/regulation;
- MCU/UI/prompts;
- Bluetooth;
- FM;
- audio mixer/amplifier;
- magnetic cradle/connectors/debug.

Для main PCB:

- Layer 2 — непрерывная ground plane;
- BM83 antenna keepout без copper и корпуса/аккумулятора перед антенной;
- FM/analog zone отделяется от DC/DC, clocks и digital buses;
- FMIN matching/ESD располагаются у antenna contact;
- audio и power grounds соединяются в контролируемой star point;
- test points предусматриваются для SYS, rails, I²C, UART, DAC prompt, BM83 L/R, RDA L/R и amplifier outputs.

## 10. Prototype strategy

Прототип собирается по KiCad prototype schematic из:

- STM32 Nucleo или подходящего G0B1 dev board;
- BM83 EVB/module adapter;
- RDA5807FP на SOP-16 adapter с required passives;
- SPI Flash module;
- mixer/analog switches;
- TPA6130A2 evaluation/breakout board;
- 40-мм 32-Ω helmet speakers;
- образцов 6-pin и 2-pin magnetic connectors;
- rear battery charger prototype.

Непроверенный generic footprint magnetic connector не переносится в PCB. Сначала покупается физический образец, затем измеряется и создаётся KiCad footprint.

## 11. Acceptance tests

### Audio

- duck attack ≤100 мс;
- FM release `1,5 с ±0,3 с`;
- prompts не clip-ят и разборчивы поверх обоих источников;
- нет слышимого pop при power, radio toggle, seek, charging transition и magnetic detach;
- стабильная работа с 16 Ω и 32 Ω dummy loads.

### FM и Bluetooth

- seek по всему диапазону 87,5–108 МГц;
- отсутствие слышимых DC/DC/Bluetooth помех в FM;
- reconnect к последнему телефону ≤5 с в обычных условиях;
- устойчивый Bluetooth link с телефоном в кармане куртки.

### Battery и charging

- runtime не менее 12 часов: FM playback, BT connected, четыре prompts в час;
- проверены battery-only и USB-present SYS modes;
- NTC блокирует charge ниже 0 °C;
- работа main module проверена до −10 °C;
- short-circuit protection обоих magnetic interfaces восстанавливается безопасно.

### Mechanical и environmental

- минимум 1000 bench mating cycles для выбранных prototype connectors без недопустимого роста contact resistance;
- IP65 spray test собранных корпусов;
- vibration/road test;
- cable strain relief;
- controlled break-away battery pack и main module;
- отсутствие давления динамиков на уши и вмешательства в EPS.

Интегрированная PCB начинается только после прохождения prototype gates по audio, FM interference, power-path и magnetic connectors.

## 12. Future ANC

ANC не входит в V1.

Для следующей ревизии:

- BM83 I²S и audio sources выводятся на internal expansion pads;
- предусматривается dedicated low-latency DSP/codec класса ADAU1787;
- поддерживается до четырёх microphones;
- helmet cradle connector заменяется на многоконтактный вариант;
- ANC настраивается под конкретную акустику шлема;
- должны сохраняться предупреждающие окружающие звуки и безопасный maximum SPL.

## 13. Commercialization gates

Перед серией необходимы:

- подтверждённый lifecycle и authorized supply FM receiver;
- Bluetooth qualification и проверка сертификатов конкретного BM83 module;
- CE/RED/EMC testing;
- battery IEC 62133 / UN 38.3 documentation;
- EN 50332-compatible volume validation;
- environmental, sweat/corrosion и cycle-life tests;
- поставщик магнитных connectors с controlled drawings и стабильной plating specification.

## 14. Implementation decomposition

Следующий implementation plan охватывает только **Phase 1 — modular prototype**:

- покупку и characterisation динамиков и magnetic connectors;
- KiCad prototype interconnect schematic;
- STM32 firmware MVP;
- FM, Bluetooth, prompts, ducking и state machines;
- rear battery power-path prototype;
- выполнение acceptance tests.

После прохождения prototype gates создаётся отдельная спецификация и план для интегрированных main, battery и cradle PCBs. ANC и commercial certification остаются отдельными последующими проектами.

## 15. Out of scope V1

- microphone;
- phone calls/HFP;
- rider-to-rider intercom;
- mobile application;
- display;
- runtime TTS;
- spoken FM station name/frequency;
- ANC;
- commercial certification.
