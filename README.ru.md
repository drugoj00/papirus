[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md)

🌐 Все наши программы: https://drugoj00.github.io/

<img src="icon.png" alt="" width="96" align="right">

# Папирус

**Клавиатура для пультов и других средств коммуникации.**

Клавиатура для Android TV, приставок и телефонов.

![Папирус](banner.png)

⭐ Если программа полезна, поставьте звезду этому репозиторию: это ничего не стоит и помогает другим её найти.

## Скачать

**Версия 14.0.** [Papirus-14.0.apk](https://github.com/drugoj00/papirus/releases/latest) (Assets) · [Releases](https://github.com/drugoj00/papirus/releases)

SHA-256: `c6c9a52b8d75df9eaa84fa79c0339d50d3488f1aad60ff27a1ee1bcc8f142ccc`

## Возможности

- Управление пультом, мышью и касанием
- Мышь с пульта: указатель, который двигают стрелками, «ОК» нажимает (Android 7 и новее)
- Варианты букв и знаков вокруг клавиши: держать OK и нажать стрелку
- Полная раскладка для ТВ и раскладка ПК со страницей знаков [ ] | « »
- Фирменная раскладка для телефона в портрете: буквы в 4 ряда и ряд цифр, клавиши шире
- Две буквы на клавишах, как на клавиатуре компьютера
- Вид раскладки «Т9»: крупные клавиши с буквами, слово угадывается по словарю; клавишу рядом с пробелом, строку быстрых знаков и ширину клавиш можно настроить
- Разделённая клавиатура и перестановка клавиш мышью, пальцем или пультом
- Темы, шрифты, свои цвета, плавающее окно; тема настроек отдельно
- Вкладки «Портрет» и «Ландшафт» со своими настройками вида, в ландшафте и на приставке разделы слева; у каждой строки и блока свои высота, размер, цвета и обводка
- Подсказки без интернета, набор свайпом, буфер обмена с шаблонами, выделение текста по строкам, калькулятор, эмодзи
- Свои гифки без интернета в панели эмодзи
- Гифки из интернета (KLIPY) с поиском, только G и PG, по умолчанию выключены
- Подсказки менеджера паролей на клавиатуре (Android 11 и новее)
- Настройки в файл и обратно: копии с датой и временем, список найденных копий
- Обновление программы и языков из самой программы
- Дополнительные языки отдельными файлами, всего 37: находятся поиском, скачиваются и ставятся прямо из программы ([papirus-languages](https://github.com/drugoj00/papirus-languages))
- Включение по ADB без компьютера
- Без рекламы

## Скриншоты

<img src="screenshots/n1_download_languages.png" width="215" alt=""> <img src="screenshots/n2_hungarian.png" width="215" alt="">

<img src="screenshots/m1_tv_two_letters.png" width="430" alt=""> <img src="screenshots/m2_phone_two_letters.png" width="430" alt=""> <img src="screenshots/m3_tv_mouse.png" width="430" alt=""> <img src="screenshots/m4_phone_languages.png" width="430" alt="">

<img src="screenshots/h1_tv.png" width="430" alt=""> <img src="screenshots/h2_phone.png" width="215" alt=""> <img src="screenshots/h3_settings.png" width="215" alt=""> <img src="screenshots/h4_colors.png" width="215" alt="">

<img src="screenshots/g1_phone_keys.png" width="215" alt=""> <img src="screenshots/g2_phone_gifs.png" width="215" alt=""> <img src="screenshots/g3_tv_keys.png" width="430" alt=""> <img src="screenshots/g4_tv_gifs.png" width="430" alt="">

<img src="screenshots/l1_tv_dark.png" width="430" alt=""> <img src="screenshots/l6_ring_digit.png" width="430" alt=""> <img src="screenshots/l2_tv_light.png" width="430" alt=""> <img src="screenshots/l4_tv_classic.png" width="430" alt=""> <img src="screenshots/l5_tv_black.png" width="430" alt=""> <img src="screenshots/l7_settings.png" width="430" alt=""> <img src="screenshots/l8_pc.png" width="430" alt=""> <img src="screenshots/l9_pc_signs.png" width="430" alt="">

<img src="screenshots/p1_dark.png" width="215" alt=""> <img src="screenshots/p2_light.png" width="215" alt=""> <img src="screenshots/p5_suggestions.png" width="215" alt=""> <img src="screenshots/p6_symbols.png" width="215" alt=""> <img src="screenshots/p8_calculator.png" width="215" alt=""> <img src="screenshots/p7_emoji.png" width="215" alt=""> <img src="screenshots/p9_settings.png" width="215" alt=""> <img src="screenshots/p10_split.png" width="215" alt="">

## Требования

Android 5.0 и новее. Разрешения: вибрация, сеть (включение по ADB на самом устройстве, обновление программы и языков и гифки из интернета) и установка обновлений; на Android 9 и старше ещё доступ к памяти, он спрашивается только при сохранении и восстановлении копии настроек. Для мыши с пульта нужен Android 7 или новее и отдельная служба «Специальных возможностей», по умолчанию выключенная: она получает нажатия кнопок и может нажимать на экране; права читать написанное на экране у неё нет. Версия 7.0 проверена на Android 17 (эмулятор телефона), 16 (эмулятор ТВ) и 9 (ТВ-приставка); на Android 15 (телефон Samsung) проверялась 5.0; эмодзи на Android 6 проверялись в 3.0, на Android 10 и 12 проверялась 1.0; на планшетах не проверялось. Версия 8.0 (шаблоны в буфере) проверена на Android 17 (эмулятор телефона) и 16 (эмулятор ТВ); на Android 15 (телефон Samsung) проверена частично, на ТВ-приставке не проверялась. Версия 9.0 (выделение текста) проверена на Android 17 (эмулятор телефона); кнопки выделения на широкой раскладке «как на ТВ» проверены на Android 15 (телефон Samsung). Версия 10.0 (Т9) проверена на Android 12 (ТВ-приставка, пультом через adb, не живым пультом), 15 и 10 (телефоны Samsung); мышью, в полях паролей и чисел на экране не проверялась. Версия 11.0 (грузинский и корейский) проверена на Android 12 (ТВ-приставка, пультом через adb), 15 (телефон Samsung) и 17 (эмулятор телефона); перевод настроек на эти два языка на экране и носителем языка не проверялся. Версия 12.0 (настройки Т9) проверена на Android 15 (телефон Samsung), 12 (Pixel 3 в ландшафте с пультом) и 17 (эмулятор телефона); мышь в Т9 на экране не проверялась. Китайский (13.0) проверен пальцем на телефоне и на приставке; мышью и пультом пока не проверялся. Версия 14.0 (выбор устройства, удаление и добавление клавиш) проверена пальцем на Android 15 (телефон Samsung) и на эмуляторе ТВ с Android 8 (выбор устройства пультом, чистая установка с русским языком системы); пульт и мышь в окне удаления и добавления клавиш не проверялись.

Гифки из интернета: по умолчанию выключены, только G и PG. Гифка вставляется в программы, которые принимают картинки с клавиатуры (Android 7.1 и новее); из мессенджеров проверен только Telegram. Если включить гифки из интернета, сервис KLIPY получает слова из поиска гифок, IP-адрес и случайный номер установки. Остальной набираемый текст не отправляется. Общий ключ KLIPY один на всех, число запросов по нему ограничено; можно подключить свой ключ через мастер. Папирус не связан с KLIPY.

Словари подсказок: [FrequencyWords](https://github.com/hermitdave/FrequencyWords) (Hermit Dave), CC BY-SA 4.0. AndroidX Autofill (Apache 2.0).

## Новости и помощь

- Тема на 4PDA: https://4pda.to/forum/index.php?showtopic=1130474
- Telegram: [t.me/PhoneInWindowSound](https://t.me/PhoneInWindowSound)

## Поддержать проект

Программа бесплатная. Если она вам полезна, можно поддержать разработку банковской картой, Google Pay или USDT. Для USDT только сеть TRON (TRC20): монеты, отправленные по другой сети, теряются.

- Картой или Google Pay (от 50 грн): https://secure.wayforpay.com/button/bba92579a4647
- USDT (TRON TRC20): `TXk32CLkwJryTqhmkw6urcM5CacJgPsSpJ`
