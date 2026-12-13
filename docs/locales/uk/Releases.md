# Релізи

Історія релізів кліппера. Будь ласка, див. [installation](Installation.md) для отримання інформації про встановлення Клиппера.

## Klipper 0.14.0

Available on 20261120. Major changes in this release:

* The internal kinematic processing and step generation code has been enhanced. This includes:
   * Improved responsiveness in the motion planner. It now tries to stay 1 second ahead of the printer hardware (reduced from 2 seconds previously).
   * It is now possible for standard `G1` commands to move more than 4 axes simultaneously. Extra axes may be defined at run-time by mapping manual_stepper objects to g-code ids.
   * A new general_cartesian kinematics module supports a wide range of printer hardware via user provided motion formulas.
   * The internal step generation code has been enhanced to better utilize multiple host CPU cores. This includes utilizing a thread per stepper motor, improved fine grain locking, exported OS visible thread names, and background threads for file reading.
   * Improved responsiveness during manual_stepper homing operations (it no longer waits for the full movement time before processing future moves).
* The internal bed probing code has been enhanced. Notable features include:
   * New support for nozzle/bed "tap" probing with both "eddy current" sensors and "load cell" sensors.
   * Homing of a Z axis with a bed probe will now internally utilize the probing code (instead of the "endstop" code).
* Several micro-controller improvements:
   * The stm32h7 chips have been optimized. The stm32h723 chip now runs at 520Mhz and the stm32h750 runs at 480Mhz. Their internal GPIO manipulation code has been optimized to obtain higher output rates. The stepper code has also been optimized to allow for "step on both edges" at higher speeds.
   * The lpc176x micro-controllers now support CANbus.
   * Micro-controllers with small flash sizes now support more code size options during "make menuconfig".
   * Improved hardware PWM accuracy on stm32 and rp2xxx micro-controllers.
   * An i2c error detected by the micro-controller will no longer directly cause a "shutdown" event. These errors are now forwarded to the host code for improved error handling.
   * New support for rp2350b and lgt8f328p micro-controllers.
* New modules:
   * New load cell ADC sensors: ads131m0x, cs1237
   * New accelerometers: bmi160
   * Other modules: tmc5262, static_pwm_clock
* Кілька виправлення помилок і очищення коду.

## Klipper 0.13.0

Available on 20250411. Major changes in this release:

* New "sweeping vibrations" resonance testing mechanism for input shaper.
* Fans and GPIO pins can now be assigned a formula (via Jinja2 "templates").
* The bed_mesh code now supports "adaptive bed mesh". The area probed can be adjusted for the size of the print.
* A new `minimum_cruise_ratio` kinematic parameter has been added (it replaces the previous `max_accel_to_decel` parameter).
* Several new sensors added:
   * Support for ldc1612 "eddy" current sensors. This includes probing support, fast "scan" probing, and temperature calibration.
   * New support for "load cell" measurements. Support for connecting these load cells to hx71x and ads1220 ADC sensors.
   * Support for BMP180, BMP388, and SHT3x temperature sensors. Support for measuring temperature with ADS1x1x ADC chips.
   * New lis3dh and icm20948 accelerometer support.
   * Support for mt6816 and mt6826s "hall angle" sensors.
* New micro-controller improvements:
   * New support for rp2350 micro-controllers.
   * Existing rp2040 chips now run at 200MHz (up from 125Mhz).
   * The micro-controller code can now define many more commands (up to 16384 from 128).
* Other modules added: aip31068_spi, canbus_stats, error_mcu, garbage_collection, pwm_cycle_time, pwm_tool, garbage_collection.
* Кілька виправлення помилок і очищення коду.

## Klipper 0.12.0

Available on 20231110. Major changes in this release:

* Support for COPY and MIRROR modes on IDEX printers.
* Several micro-controller improvements:
   * Support for new ar100 and hc32f460 architectures.
   * Support for stm32f7, stm32g0b0, stm32g07x, stm32g4, stm32h723, n32g45x, samc21, and samd21j18 chip variants.
   * Improved DFU and Katapult reboot handling.
   * Improved performance on USB to CANbus bridge mode.
   * Improved performance on "linux mcu".
   * New support for software based i2c.
* New hardware support for tmc2240 stepper motor drivers, lis2dw12 accelerometers, and aht10 temperature sensors.
* New axis_twist_compensation and temperature_combined modules added.
* New support for gcode arcs in XY, XZ, and YZ planes.
* Кілька виправлення помилок і очищення коду.

## Клиппер 0.11.0

В наявності 20221128. Основні зміни цього релізу:

* Trinamic stepper моторний драйвер "покроковий на обох краях" оптимізація.
* Підтримка Python3. Код хосту Klipper працюватиме з Python2 або Python3.
* Розширена підтримка автобусів CAN. Підтримка автобуса CAN на rp2040, stm32g0, stm32h7, же51, а також54 чіпс. Підтримка режиму "USB до CAN".
* Підтримка завантажувача CanBoot.
* Підтримка акселерометрів mpu9250 та mpu6050.
* Поліпшення обробки помилок для макс31856, макс31855, макс31865 та датчиків температури макс6675.
* Тепер можна налаштувати світлодіоди для оновлення під час тривалої роботи команд G-Code за допомогою світлодіода "template" підтримки.
* Кілька покращення мікроконтролерів. Нова підтримка стм32х743, стм32х750, стм32л412, стм32г0б1, же70, однаково51, а також54 чіпси. Підтримка i2c читати на atsamd і stm32f0. Устаткування для підтримки ромму на стм32. Передача сигналу на основі Linux mcu. Нова підтримка rp2040 для "зробити спалах", i2c, і rp2040-e5 USB errata.
* Додано нові модулі: кут, dac084S085, remove_object, led, mpu9250, pca9632, smart_effector, z_thermal_adjust. Додана нова дельтесія. Додано новий інструмент для сміття.
* Кілька виправлення помилок і очищення коду.

## Клиппер 0.10.0

Доступно на 20210929. Основні зміни цього релізу:

* Підтримка "Мульти-МКУ Хімінг". Тепер можливо для крокової двигуна і її торцевої поверхні, щоб бути провідовані до окремих мікроконтролерів. Це спрощує сережку зондів Z на «тулкові дошки».
* Klipper тепер має [Community Discord Server](https://discord.klipper3d.org) і [Community Discourse Server](https://community.klipper3d.org).
* Веб-сайт [Klipper](https://www.klipper3d.org) тепер використовує інфраструктуру "mkdocs". Є також проект [Klipper Translations](https://github.com/Klipper3d/klipper-translations).
* Автоматична підтримка флеш-пам'яті через sdcard на багатьох дошках.
* Новий кінематичний супровід принтерів "Hybrid CoreXY" та "Hybrid CoreXZ".
* Klipper тепер використовує `rotation_distance`, щоб налаштувати кроковий двигун відстані.
* Основний код хіпппера тепер може безпосередньо спілкуватися з мікроконтролерами за допомогою автобуса CAN.
* Нова система "моделювання" Внутрішнє оновлення руху кліппера і результати датчиків можна відслідковувати і записувати для аналізу.
* Драйвери від Trinamic stepper тепер постійно контролюються за похибками.
* Підтримка мікроконтролера rp2040.
* Система "make" тепер використовує kconfiglib.
* Багато додаткових модулів додано: ds18b20, дублікати_pin_override, filament_motion_sensor, палітра2, рух_report, pca9533, пульс_counter, save_variables, sdcard_loop, температура_host, температура_mcu
* Кілька виправлення помилок і очищення коду.

## Клиппер 0.9.0

Доступно на 20201020. Основні зміни цього релізу:

* Підтримка "Вступне формування" - механізм контрактного резонансу принтера. Це може зменшити або усунути «забірка» в друку.
* Нова система "Smooth Тиск Advance" Це реалізує «Пресурний аванс» без введення миттєвих змін швидкості. Також тепер можна налаштовувати тиск заздалегідь за допомогою методу «Тунінг Вежа».
* Статус на сервери Ця програма забезпечує інтерфейс JSON до Klipper.
* РК-дисплей і меню тепер конфігуруються за допомогою мови шаблона Jinja2.
* Драйвери для крокових двигунів TMC2208 тепер можуть використовуватися в режимі "standalone".
* Покращено підтримку BL-Touch v3.
* Покращення ідентифікації USB. Klipper тепер має власний код ідентифікації USB і мікроконтролери тепер можуть повідомити свої унікальні серійні номери під час ідентифікації USB.
* Новий кінематичний супровід принтерів "Rotary Delta" та "CoreXZ".
* Мікро-контролерні поліпшення: підтримка стм32ф070, підтримка стм32ф207, підтримка штифтів GPIO на "Linux MCU", стм32 "HID bootloader" підтримка, підтримка ЧІТ завантажувача, підтримка MKS Robin.
* Покращується обробка подій на Python "збір".
* Додано багато додаткових модулів: adc_scaled, adxl345, bme280, дисплей_status, extruder_stepper, fan_generic, hall_filament_width_sensor, htu21d, homing_heaters, вхід_shaper, lm75, print_stats, резонанс_tester, формаr_calibrate, query_adc, граф_accelerometer, граф_extruder, графік_motion, граф_shaper, граф_temp_sensor, whconsole
* Кілька виправлення помилок і очищення коду.

### Klipper 0.9.1

Доступно на 20201028. Випускають тільки виправлення помилок.

## Klipper 0.8.0

Доступно на 20191021. Основні зміни цього релізу:

* Підтримка шаблонів G-Code. G-Code в файлі конфігурації тепер оцінюється з мовою шаблону Jinja2.
* Удосконалення драйверів Trinamic stepper:
   * Нова підтримка драйверів TMC2209 та TMC5160.
   * Покращений DUMP_TMC, SET_TMC_CURRENT та INIT_TMC G-Code команди.
   * Покращена підтримка обробки TMC UART з аналоговим мюксом.
* Покращується панування, пров'язка, та підтримка рівня постільної білизни:
   * Новий посібник_probe, ліжко_screws, гвинти_tilt_adjust, skew_correction, Safe_z_home модулі додано.
   * Підвищений багатокамерний протез з медіанами, середнім і патологічною логікою.
   * Удосконалено документацію для BL-Touch, калібрування зондів, калібрування торцевої поверхні, калібрування дельти, калібрування сенсорів, калібрування торцевої фази.
   * Покращена підтримка хмелю на великій осі Z.
* Багато покращення мікроконтролю Klipper:
   * Клиппер перевантажений до: SAM3X8C, SAM4S8C, SAMD51, STM32F042, STM32F4
   * Нові драйвери USB CDC на SAM3X, SAM4, STM32F4.
   * Підвищена підтримка спалаху Klipper над USB.
   * Програмне забезпечення SPI підтримки.
   * Відмінно поліпшують температурний фільтр на LPC176x.
   * У мікроконтролері можна налаштувати ранні параметри вихідного шпильки.
* Новий сайт з документацією Klipper: http://klipper3d.org/
   * Klipper тепер має логотип.
* Експериментальна підтримка полярних і "знімних лебідок" кінематики.
* Файл config тепер може містити інші файли config.
* Багато додаткових модулів додано: дошка_pins, контролер_fan, затримка_gcode, dotstar, filament_switch_sensor, прошивка_retraction, gcode_arcs, gcode_button, heater_generic, Manual_stepper, mcp4018, mcp4728, неопіксел, pause_resume, відповідь, температура_sensor tsl1401cl_filament_width_width_sensor, tuning_tower
* Додано багато додаткових команд: RESTORE_GCODE_STATE, SAVE_GCODE_STATE, SET_GCODE_VARIABLE, SET_HEATER_TEMPERATURE, SET_IDLE_TIMEOUT, SET_TEMPERATURE_FAN_TARGET
* Кілька виправлення помилок і очищення коду.

## Klipper 0.7.0

Доступно на 20181220. Основні зміни цього релізу:

* Кліппер тепер підтримує "меш" вирівнювання ліжка
* Нова підтримка калібрування дельта "enhanced" (калібрує друк x/y розмірів на принтерах дельта)
* Підтримка конфігурації пускової конфігурації драйверів двигуна Trinamic stepper (tmc2130, tmc2208, tmc2660)
* Покращена підтримка датчиків температури: MAX6675, MAX31855, MAX31856, MAX31865, користувацькі америсти, загальні датчики стилю pt100
* Кілька нових модулів: температура_фан, sx1509, сила_move, mcp4451, z_tilt, quad_gantry_level, endstop_phase, bltouch
* Додано кілька нових команд: SAVE_CONFIG, SET_PRESSURE_ADVANCE, SET_GCODE_OFFSET, SET_VELOCITY_LIMIT, STEPPER_BUZZ, TURN_OFF_HEATERS, M204, користувальницький g-код макроси
* Підтримувані РК-дисплей:
   * Підтримка меню run-time
   * Нові іконки відображення
   * Підтримка "uc1701" та "sd1306"
* Додаткова підтримка мікроконтролерів:
   * Klipper відобразив: LPC176x (Smoothieboards), SAM4E8E (Duet2), SAMD21 (Arduino Zero), STM32F103 («Синій таблетка», atmega32u4
   * Новий генератор USB CDC драйвер реалізований на AVR, LPC176x, SAMD21 і STM32F103
   * Підвищення продуктивності на процесорах ARM
* Код кінематики переписано для використання "інеративного розчинника"
* Нові автоматичні тестові випадки для програмного забезпечення Klipper
* Багато нових прикладних конфігураційних файлів для звичайних принтерів
* Документація оновлень для завантажувачів, бенчмаркінгу, мікроконтролерів, конфігураційних перевірок, пін-картування, налаштування скибочка, упаковка та багато іншого
* Кілька виправлення помилок і очищення коду

## Клиппер 0.6.0

Доступно на 20180331. Основні зміни цього релізу:

* Підвищений обігрівач і контролер перевірки апаратної недостатності
* Підтримка зон Z
* Початкова підтримка автоматичного калібрування параметрів на deltas (через нову команду delta_calibrate)
* Початкова підтримка відшкодування постільної білизни (через ліжко_tilt_calibrate team)
* Початкова підтримка "безпечне хемінування" і захоплення
* Початкова підтримка відображення статусу на RepRapDiscount стиль 2004 та 12864 дисплей
* Нові багатопрофільні вдосконалення:
   * Підтримка спільних обігрівачів
   * Початкова підтримка подвійних перевезень
* Підтримка налаштування декількох кроків за віссю (наприклад, подвійний Z)
* Підтримка користувацьких цифрових та подвійних вихідних штифтів (з новим командуванням SET_PIN)
* Початкова підтримка "віртуальної sdcard", яка дозволяє друкувати безпосередньо з Klipper (допомагає на машинах занадто повільно працювати OctoPrint)
* Підтримка встановлення різних довжини руки на кожну вежу дельти
* Підтримка команд G-Code M220/M221 (швидкий фактор перенападу / зовнішній фактор)
* Кілька оновлень документації:
   * Багато нових прикладних конфігураційних файлів для звичайних принтерів
   * Новий приклад конфігурації MCU
   * Новий приклад налаштовування датчика bltouch
   * Нові запитання, перевірка конфігурації та документи G-Code
* Початкова підтримка тестування безперервної інтеграції на всіх github комітує
* Кілька виправлення помилок і очищення коду

## Клиппер 0.5.0

Доступно на 20171025. Основні зміни цього релізу:

* Підтримка принтерів з декількома екструдери.
* Початкова підтримка роботи на Beaglebone PRU. Початкова підтримка дошки Реплікапе.
* Початкова підтримка запуску коду мікроконтролера в режимі реального часу Linux.
* Підтримка декількох мікроконтролерів. (Приміром, можна контролювати екструдер з одним мікроконтролером і іншим способом.) Синхронізація програмного забезпечення здійснюється для узгодження дій мікроконтролерів.
* Покрокове підвищення продуктивності (20Mhz AVRs до 189K кроків на другий).
* Підтримка контролінгу servos та підтримки для очищення вентиляторів охолодження соплів.
* Кілька виправлення помилок і очищення коду

## Клиппер 0.4.0

Доступно на 20170503. Основні зміни цього релізу:

* Покращена установка на верстатах Малина Пі. Більшість інсталяції тепер списується.
* Підтримка кінематики ядра
* Документація оновлень: Новий документ Кінематики, новий посібник з налаштування тиску, новий приклад конфігурації файлів та багато іншого
* Покрокове підвищення продуктивності (20Mhz AVR над 175K кроків на другий, Arduino Due over 460K)
* Підтримка автоматичних мікроконтролерних скидок. Підтримка скидок через toggling USB живлення на Raspberry Pi.
* Алгоритм передового тиску тепер працює з зовнішнім виглядом, щоб зменшити зміни тиску під час повороту.
* Підтримка обмеження швидкості руху зигзаг
* Підтримка датчиків AD595
* Кілька виправлення помилок і очищення коду

## Клиппер 0.3.0

Доступно на 20161223. Основні зміни цього релізу:

* Покращена документація
* Підтримка роботів з дельта кінематичні
* Підтримка Arduino Мікроконтролер (ARM cortex-M3)
* Підтримка мікроконтролерів USB на основі AVR
* Підтримка алгоритму "Попередня робота" - він зменшує ooze під час друку.
* Нова функція "Степовий фазований торець" - дозволяє більш високу точність на торцевій панелі.
* Підтримка команд "розширених g-кодів" таких як "допомоги", "restart", "status".
* Підтримка перезавантаження конфігурації Klipper та перезавантаження програмного забезпечення, видаючи команду "restart" з терміналу.
* Покрокове підвищення продуктивності (20Mhz AVRs до 158K кроків на другий).
* Поліпшення звіту про помилку. Більшість помилок в даний час відображається через термінал разом з допомогою того, як вирішити.
* Кілька виправлення помилок і очищення коду

## Клиппер 0.2.0

Початковий реліз кліппера. Доступно на 20160525. Основні можливості, доступні в початковому випуску, включають:

* Базова підтримка картоперіанських принтерів (попелиці, екструдер, підігріване ліжко, вентилятор охолодження).
* Підтримка спільних команд g-коду. Підтримка інтерфакції з OctoPrint.
* Прискорення та перегляд
* Підтримка мікроконтролерів AVR через стандартні серійні порти
