[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md)

🌐 All our programs: https://drugoj00.github.io/

<img src="icon.png" alt="" width="96" align="right">

# Papyrus

**A keyboard for remotes and other means of communication.**

A keyboard for Android TV, TV boxes and phones.

![Papyrus](banner.png)

⭐ If the app is useful, please star this repository: it costs nothing and helps others find it.

## Download

**Version 21.0.** [Papirus-21.0.apk](https://github.com/drugoj00/papirus/releases/latest) (Assets) · [Releases](https://github.com/drugoj00/papirus/releases)

SHA-256: `3fea5976b8f28a83307ad9bdbc5a2359daa6b3fdf2c840bbccee42a4e0583211`

## Features

- Control with a remote, mouse and touch
- Mouse from the remote: a pointer moved with the arrows, OK clicks (Android 7 and newer)
- Letter and symbol variants around the key: hold OK and press an arrow
- Full TV layout and a PC layout with a [ ] | « » symbol page
- Signature phone portrait layout: 4 letter rows and a number row, wider keys (Russian and Ukrainian)
- Two letters on keys, like on a PC
- "T9" layout style: large keys with letters, the word is guessed from the dictionary; the key next to the space bar, a row of quick signs and the key width can be set up
- Split keyboard and key rearranging by mouse, finger or remote
- Themes, fonts, your own colors, floating window; separate settings theme
- Portrait and Landscape tabs with their own look settings, in landscape and on TV the sections are on the left; every row and block has its own height, size, colors and outline
- Offline suggestions, swipe typing, clipboard with templates, text selection by line, calculator, emoji
- Skins of the look: save your own and use the ready-made "Like Gboard" light and dark ones; a skin goes to a file, as text or through the clipboard
- Own layout from blocks: rows from text, with the language letters, digits and any service keys
- Undo and redo with the "↶" icon: in the icon row, in the top symbol row and on the ?123 page
- Your own offline GIFs in the emoji panel
- Internet GIFs (KLIPY) with search, G and PG only, off by default
- Password manager suggestions on the keyboard (Android 11 and newer)
- Settings to a file and back: copies with date and time, a list of found copies
- In-app updates of the program and the languages
- Extra languages as separate files, 37 of them: found by search, downloaded and removed right from the program, with no installation ([papirus-languages](https://github.com/drugoj00/papirus-languages))
- Enable via ADB without a computer
- No ads

## Screenshots

<img src="screenshots/n1_download_languages.png" width="215" alt=""> <img src="screenshots/n2_hungarian.png" width="215" alt="">

<img src="screenshots/m1_tv_two_letters.png" width="430" alt=""> <img src="screenshots/m2_phone_two_letters.png" width="430" alt=""> <img src="screenshots/m3_tv_mouse.png" width="430" alt=""> <img src="screenshots/m4_phone_languages.png" width="430" alt="">

<img src="screenshots/h1_tv.png" width="430" alt=""> <img src="screenshots/h2_phone.png" width="215" alt=""> <img src="screenshots/h3_settings.png" width="215" alt=""> <img src="screenshots/h4_colors.png" width="215" alt="">

<img src="screenshots/g1_phone_keys.png" width="215" alt=""> <img src="screenshots/g2_phone_gifs.png" width="215" alt=""> <img src="screenshots/g3_tv_keys.png" width="430" alt=""> <img src="screenshots/g4_tv_gifs.png" width="430" alt="">

<img src="screenshots/l1_tv_dark.png" width="430" alt=""> <img src="screenshots/l6_ring_digit.png" width="430" alt=""> <img src="screenshots/l2_tv_light.png" width="430" alt=""> <img src="screenshots/l4_tv_classic.png" width="430" alt=""> <img src="screenshots/l5_tv_black.png" width="430" alt=""> <img src="screenshots/l7_settings.png" width="430" alt=""> <img src="screenshots/l8_pc.png" width="430" alt=""> <img src="screenshots/l9_pc_signs.png" width="430" alt="">

<img src="screenshots/p1_dark.png" width="215" alt=""> <img src="screenshots/p2_light.png" width="215" alt=""> <img src="screenshots/p5_suggestions.png" width="215" alt=""> <img src="screenshots/p6_symbols.png" width="215" alt=""> <img src="screenshots/p8_calculator.png" width="215" alt=""> <img src="screenshots/p7_emoji.png" width="215" alt=""> <img src="screenshots/p9_settings.png" width="215" alt=""> <img src="screenshots/p10_split.png" width="215" alt="">

## Requirements

Android 5.0 or newer. Permissions: vibration, network (to enable the keyboard via ADB on the device itself, for updates of the program and the languages and for internet GIFs), installing updates and removing languages installed as separate apps, the microphone (only for the own voice window of Papyrus, asked on first use); on Android 9 and older also access to storage, asked only when saving or restoring a copy of the settings. The remote mouse needs Android 7 or newer and a separate Accessibility service, off by default: it receives button presses and can tap the screen; it has no right to read what is on the screen. Version 7.0 was tested on Android 17 (phone emulator), 16 (TV emulator) and 9 (TV box); on Android 15 (Samsung phone) 5.0 was tested; emoji on Android 6 were tested with 3.0, Android 10 and 12 with 1.0; not tested on tablets. Version 8.0 (clipboard templates) was tested on Android 17 (phone emulator) and 16 (TV emulator); on Android 15 (Samsung phone) only partly, and not on a TV box. Version 9.0 (text selection) was tested on Android 17 (phone emulator); the selection buttons of the wide "like on TV" layout were tested on Android 15 (Samsung phone). Version 10.0 (T9) was tested on Android 12 (TV box, with remote-control events sent over adb, not a live remote), 15 and 10 (Samsung phones); not tested with a mouse, nor in password and number fields on a screen. Version 11.0 (Georgian and Korean) was tested on Android 12 (TV box, remote-control events over adb), 15 (Samsung phone) and 17 (phone emulator); the translated settings of the two languages were not checked on a screen or by a native speaker. Version 12.0 (T9 settings) was tested on Android 15 (Samsung phone), 12 (Pixel 3 in landscape with a remote control) and 17 (phone emulator); the mouse in T9 was not checked on a screen. Chinese (13.0) was tested by finger on a phone and on a TV box; not tested with a mouse or a remote control. Version 14.0 (choice of the device, deleting and adding keys) was tested by finger on Android 15 (Samsung phone) and on a TV emulator with Android 8 (choice of the device with a remote control, clean installation with a Russian system). Version 15.0 (English in password, email and address fields, the language remembered for each app, the remote control and the mouse in the key window): the remote control, including the ✓ key in the "+" window, was tested on a TV emulator with Android 8; the mouse with its wheel, the switch to English in password, email and address fields and the language remembered for each app on an emulator with Android 17, together with the update from 14.0; on Android 14 (Samsung phone) only the opening of the settings was tested; a real TV box and Pixel 3 were not tested. Version 16.0 (undo and redo, languages without installation): tested on an emulator with Android 17 (phone: the icon row, the ?123 page, landscape, another app, downloading languages without installation, typing in a downloaded language, removing several languages at once) and on a TV emulator with Android 8 (remote control: downloading and removing a language); on Android 15 (Samsung phone) only the update from 15.0 was tested; a real TV box was not tested. Version 17.0 (skins, custom layout): tested on an emulator with Android 17 (phone: update from 16.0, the dark "Like Gboard" skin, the "Custom" view with rows across the full width, settings) and on a TV emulator with Android 8 (remote control: update from 16.0, applying a skin); on a Samsung phone with Android 14: skins, saving a skin of your own, the layout editor, portrait and landscape; a real TV box was not tested. Version 18.0: checked on an Android TV box (keyboard view, Shift states) and on a Samsung phone with Android 14 (update from 17.0, portrait).

Internet GIFs: off by default, G and PG only. A GIF is inserted into apps that accept pictures from a keyboard (Android 7.1 and newer); among messengers only Telegram was checked. If you turn on internet GIFs, the KLIPY service receives your GIF search words, IP address and a random install number. The rest of what you type is not sent. One KLIPY key is shared by everyone and the number of requests is limited; you can connect your own key through the wizard. Papyrus is not affiliated with KLIPY.

Suggestion dictionaries: [FrequencyWords](https://github.com/hermitdave/FrequencyWords) (Hermit Dave), CC BY-SA 4.0. AndroidX Autofill (Apache 2.0).

## News and help

- 4PDA topic (Russian): https://4pda.to/forum/index.php?showtopic=1130474
- Telegram: [t.me/PhoneInWindowSound](https://t.me/PhoneInWindowSound)

## Support the project

The app is free. If you find it useful, you can support development with a bank card, Google Pay or USDT. For USDT use the TRON (TRC20) network only: coins sent over another network are lost.

- Card or Google Pay (from 50 UAH): https://secure.wayforpay.com/button/bba92579a4647
- USDT (TRON TRC20): `TXk32CLkwJryTqhmkw6urcM5CacJgPsSpJ`
