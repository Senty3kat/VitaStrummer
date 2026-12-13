# Vita Strummer

<p align="center">
  <img src="docs/img/screen_C_labeled.png" width="720" alt="Vita Strummer: колесо аккордов и струны">
  <br>
  <b>Колесо аккордов слева, 25 сенсорных струн справа</b>
</p>

[Русский](#русский) · [English](#english)

<a id="русский"></a>

## Русский

**Vita Strummer** — аккордовая арфа для PlayStation Vita. Она делает из консоли маленький Omnichord: левой рукой выбираешь аккорд, правой проводишь по струнам.

[Скачать последний VPK](https://github.com/Senty3kat/VitaStrummer/releases/latest)

### Как играть

Колесо слева работает в три шага:

- внешнее кольцо выбирает тонику — ноту, от которой строится аккорд;
- центр выбирает мажор или минор;
- внутреннее кольцо добавляет тип аккорда: `triad`, `7`, `maj7`, `6`, `9`, `add9`, `sus2`, `sus4`, `aug`.

Повторное касание той же тоники сбрасывает аккорд.

Струн справа 25. Без аккорда они дают хроматику от C4 до C6. С аккордом каждая пара струн берёт следующий звук аккорда вверх — от одного трезвучия получается больше четырёх октав. По струнам можно бить отдельно или проводить пальцем; задетые струны светятся, а по ним растекается цвет.

<p align="center">
  <img src="docs/img/screen_guitar_C_pos8.png" width="720" alt="Vita Strummer: режим гитары">
  <br>
  <b>Режим гитары: аппликатура, лады и позиция руки</b>
</p>

### Режимы

В верхней полосе можно переключить четыре режима:

- **Strum** — обычные струны;
- **Pad** — аккорд звучит, пока выбран, струны играют поверх;
- **Pad only** — только аккорд и большой фейдер громкости;
- **Guitar** — шестиструнный гриф с настоящими аппликатурами.

В режиме гитары видно, какие струны зажаты, где стоит рука и какая позиция аккорда выбрана. Удар получается при каждом пересечении струны, поэтому маленькое движение пальцем даёт тремоло.

Кнопка **Треугольник** включает режим тональности. На колесе появляются ступени лада, а касание ступени само ставит нужное качество аккорда. Восемь быстрых аккордов хранятся на D-pad и левом стике: **START + направление** сохраняет текущий аккорд.

Задняя панель тоже играет: правая сторона ладони глушит струны, левая сторона добавляет сустейн.

### Настройки

<p align="center">
  <img src="docs/img/screen_settings_v2.png" width="720" alt="Vita Strummer: меню настроек">
  <br>
  <b>Меню настроек открывается касанием логотипа STRUMMER</b>
</p>

В настройках пять галочек: **MIDI IN**, **MIDI OUT**, **WIDE SOUND**, **KEYBOARD IN** и **SYNTH OUT**. Первые две относятся к связи с компьютером, `WIDE SOUND` добавляет правому каналу задержку 10 мс. `KEYBOARD IN` включает приём нот с MIDI-клавиатуры, `SYNTH OUT` — отправку нот Vita на синтезатор. Оба хоста-пункта используют `vitamidi.skprx` и не работают вместе с MIDI IN/OUT. Для хоста нужен кабель с внешним питанием 5 В на VBUS. Закрыть меню можно крестиком, касанием вне панели или кнопкой **Круг**. Внизу панели стоит подпись `by Senty3kat`.

Режим, октава, транспозиция, громкость, тональность, быстрые аккорды и положение руки на грифе сохраняются в `ux0:data/Strummer/settings.bin`.

### MIDI по USB

Vita Strummer может работать как USB-MIDI устройство. Для этого нужен плагин `psvita_usb_audio_midi.skprx` из проекта [VitaMIDI](https://github.com/Senty3kat/VitaMIDI). Положите его в `ur0:tai/` и добавьте в `config.txt` под `*KERNEL`, затем перезагрузите Vita.

Готовый файл можно скачать здесь: [psvita_usb_audio_midi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/psvita_usb_audio_midi.skprx). Он нужен для связи Vita с компьютером или DAW.

Есть и другой плагин — [vitamidi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/vitamidi.skprx). Он включает на Vita режим USB-хоста для MIDI-клавиатуры. Это отдельный режим: пока он включён, Vita не видна компьютеру, а кабель должен получать внешнее питание 5 В. Теперь Vita Strummer умеет и хост; для проверки клавиатуры используйте [VitaMIDI Test-v0.1.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Combo-v0.3.vpk). Подробности — в README проекта [VitaMIDI](https://github.com/Senty3kat/VitaMIDI).

Перед подключением выключите USB-режим в VitaShell и отключите другие USB-плагины. Включите **MIDI IN** или **MIDI OUT** в настройках Vita Strummer и подключите кабель. В DAW устройство будет называться **PS Vita USB**.

- струны и гитара идут по каналу 1;
- аккорд пэда — по каналу 2, пока звучит;
- MIDI IN пока играет ноты с компьютера в хроматике.

Если нужны старые синтезаторы с разъёмом DIN-5, между Vita и синтезатором нужен USB-MIDI хост.

### Установка

1. На Vita или PS TV должны стоять **HENkaku / Ensō** и **VitaShell**.
2. Скачайте `Strummer-vX.XX.vpk` из [Releases](https://github.com/Senty3kat/VitaStrummer/releases/latest).
3. Скопируйте файл на Vita и установите его через VitaShell.

### Сборка

Готовый VPK собирает GitHub Actions в контейнере `vitasdk/vitasdk`. Логику и превью экрана можно проверить на обычном компьютере без Vita SDK:

```bash
make -C host test
python3 host/preview.py
```

Тесты создают демонстрационные WAV и PNG-превью в `host/out`.

### Лицензия

[MIT](LICENSE) — можно брать, менять и делать свою версию. Клиент USB-MIDI из `third_party/psvita-usb-audio-midi` распространяется по своей лицензии MIT.

---

<a id="english"></a>

## English

<p align="center">
  <img src="docs/img/screen_C_labeled.png" width="720" alt="Vita Strummer: chord wheel and strings">
  <br>
  <b>Chord wheel on the left, 25 touch strings on the right</b>
</p>

**Vita Strummer** turns a PlayStation Vita into a small Omnichord. Pick a chord with your left hand and strum the touch strings with your right hand.

[Download the latest VPK](https://github.com/Senty3kat/VitaStrummer/releases/latest)

### How to play

The wheel on the left works in three steps:

- the outer ring picks the root note;
- the center picks major or minor;
- the inner ring picks the chord type: `triad`, `7`, `maj7`, `6`, `9`, `add9`, `sus2`, `sus4`, `aug`.

Tap the same root again to clear the chord.

There are 25 strings on the right. Without a chord they play chromatically from C4 to C6. With a chord, every pair of strings plays the next chord tone upward — a triad stretches over more than four octaves. You can tap single strings or swipe across many. Touched strings light up, and color spreads along each string.

<p align="center">
  <img src="docs/img/screen_guitar_C_pos8.png" width="720" alt="Vita Strummer: guitar mode">
  <br>
  <b>Guitar mode: chord shapes, frets and hand position</b>
</p>

### Modes

The top bar switches between four modes:

- **Strum** — regular strings;
- **Pad** — the chord sustains while selected, with strings on top;
- **Pad only** — chord only, with a large volume fader;
- **Guitar** — a six-string neck with real chord shapes.

In Guitar mode you can see which strings are pressed, where your hand is, and which chord position is selected. Every string crossing makes a sound, so small finger movements produce tremolo.

The **Triangle** button turns on key mode. Scale degrees appear on the wheel, and tapping a degree sets the right chord quality. Eight quick chords are stored on the D-pad and left stick: **START + direction** saves the current chord.

The rear touchpad also plays: the right half mutes the strings, the left half adds sustain.

### Settings

<p align="center">
  <img src="docs/img/screen_settings_v2.png" width="720" alt="Vita Strummer: settings menu">
  <br>
  <b>Tap the STRUMMER logo to open settings</b>
</p>

There are three checkboxes: **MIDI IN**, **MIDI OUT** and **WIDE SOUND**. The last one delays the right channel by 10 ms to make the sound wider. Close the menu with the X, by tapping outside the panel, or with the **Circle** button. The line `by Senty3kat` sits at the bottom of the panel.

Mode, octave, transpose, volume, key, quick chords and guitar hand position are saved in `ux0:data/Strummer/settings.bin`.

### USB MIDI

Vita Strummer can work as a USB-MIDI device. You need the `psvita_usb_audio_midi.skprx` plugin from [VitaMIDI](https://github.com/Senty3kat/VitaMIDI). Put it in `ur0:tai/`, add it under `*KERNEL` in `config.txt`, then reboot the Vita.

You can download the ready file here: [psvita_usb_audio_midi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/psvita_usb_audio_midi.skprx). It is used to connect the Vita to a computer or DAW.

There are five checkboxes: **MIDI IN**, **MIDI OUT**, **WIDE SOUND**, **KEYBOARD IN** and **SYNTH OUT**. The first two are for the computer, `WIDE SOUND` delays the right channel by 10 ms. `KEYBOARD IN` receives notes from a MIDI keyboard, `SYNTH OUT` sends notes from the Vita to a synth. Both host options use `vitamidi.skprx` and cannot be active together with MIDI IN/OUT. The host mode needs a cable with external 5 V power on VBUS. Close the menu with the X, by tapping outside the panel, or with the **Circle** button. The line `by Senty3kat` sits at the bottom of the panel.

Before connecting, turn off USB mode in VitaShell and disable other USB plugins. Enable **MIDI IN** or **MIDI OUT** in Vita Strummer settings and connect the cable. Your DAW will see a device called **PS Vita USB**.

- strings and guitar use channel 1;
- the pad chord uses channel 2 while it sounds;
- MIDI IN currently plays notes from the computer chromatically.

For older synths with a DIN-5 socket, use a USB-MIDI host box between the Vita and the synth.

### Installation

1. Your Vita or PS TV needs **HENkaku / Ensō** and **VitaShell**.
2. Download `Strummer-vX.XX.vpk` from [Releases](https://github.com/Senty3kat/VitaStrummer/releases/latest).
3. Copy it to the Vita and install it with VitaShell.

### Building

GitHub Actions builds the VPK in the `vitasdk/vitasdk` container. The logic and screen previews can be tested on a regular computer without the Vita SDK:

```bash
make -C host test
python3 host/preview.py
```

The tests write demo WAV files and PNG previews to `host/out`.

### License

[MIT](LICENSE) — take it, change it, and make your own better version. The USB-MIDI client in `third_party/psvita-usb-audio-midi` has its own MIT license.
