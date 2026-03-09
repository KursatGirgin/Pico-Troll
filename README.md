# Pico Troll

---

## Türkçe Açıklama

**Pico Troll**, Raspberry Pi Pico kullanarak yapılmış bir BadUSB demo projesidir.  
Pico, USB üzerinden klavye gibi davranır ve Windows’ta **Çalıştır (Run) penceresi** açarak belirlenen bir URL’yi yazar ve Enter ile açar.  

**Özellikler:**
- Pico takıldığında otomatik çalışır
- Windows işletim sisteminde URL’yi varsayılan tarayıcıda açar
- Eğitim / demo amaçlıdır, sisteme zarar vermez

---

### Kullanım

1. Raspberry Pi Pico’ya **CircuitPython** yükleyin:  
   https://circuitpython.org/board/raspberry_pi_pico/  
2. Pico’yu bilgisayara takın, `CIRCUITPY` sürücüsünü açın  
3. Aşağıdaki Python dosyasını Pico’ya kopyalayın ve `code.py` olarak kaydedin:

```python
import time
import usb_hid
from adafruit_hid.keyboard import Keyboard
from adafruit_hid.keycode import Keycode
from adafruit_hid.keyboard_layout_us import KeyboardLayoutUS

kbd = Keyboard(usb_hid.devices)
layout = KeyboardLayoutUS(kbd)

time.sleep(1.5)

kbd.press(Keycode.GUI, Keycode.R)
kbd.release_all()

time.sleep(0.5)

layout.write("https://www.youtube.com/watch?v=dQw4w9WgXcQ")
kbd.press(Keycode.ENTER)
kbd.release_all()

Pico’yu takınca script otomatik çalışacaktır ve URL açılacaktır.

English Description

Pico Troll is a BadUSB demo project using the Raspberry Pi Pico.
The Pico acts as a USB keyboard and opens the Run dialog on Windows, types a URL, and presses Enter to open it in the browser.

Features:

Runs automatically when Pico is plugged in

Opens the URL in the default browser on Windows

Safe for educational/demo purposes, does not harm the system

Usage

Install CircuitPython on your Raspberry Pi Pico:
https://circuitpython.org/board/raspberry_pi_pico/

Plug the Pico into your computer and open the CIRCUITPY drive

Copy the following Python file to Pico as code.py:

import time
import usb_hid
from adafruit_hid.keyboard import Keyboard
from adafruit_hid.keycode import Keycode
from adafruit_hid.keyboard_layout_us import KeyboardLayoutUS

kbd = Keyboard(usb_hid.devices)
layout = KeyboardLayoutUS(kbd)

time.sleep(1.5)

kbd.press(Keycode.GUI, Keycode.R)
kbd.release_all()

time.sleep(0.5)

layout.write("https://www.youtube.com/watch?v=dQw4w9WgXcQ")
kbd.press(Keycode.ENTER)
kbd.release_all()

When you plug in the Pico, the script will run automatically and open the URL.
