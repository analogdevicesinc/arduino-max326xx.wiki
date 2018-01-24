### Learn how to use the function calls on Maxim boards:

| Functions | [Arduino Reference](https://www.arduino.cc/en/Reference/HomePage)  | Maxim's API | Details |
| --- | --- | --- | --- |
| `attachInterrupt()`<br/>`detachInterrupt()` | `digitalPinToInterrupt(pin)` required as 1st argument on some boards | `digitalPinToInterrupt(pin)` should not be used |  |
| `analogReference()` | type of reference can be one of:<br/> DEFAULT, INTERNAL, INTERNAL1V1, INTERNAL2V56, or EXTERNAL | type of reference can be either DEFAULT or EXTERNAL |
| `analogRead()` | number of pins varies by board | A0 to A5 available with restriction.<br/>A0 and A4 are connected to same pin, similarly A1 and A5.<br/>A0 to A3 range 0-1.2v<br/>A4 to A5 range 0-6v.<br/>On reset A4, A5, A2, A3 are active. | Use functions:<br/>`changeA0_A4()`<br/>`changeA4_A0()`<br/>`changeA1_A5()`<br/>`changeA5_A1()`<br/>to switch between channels. |
| `analogWrite()` | Few pins can be used for PWM output | Any GPIO pin can be used to output PWM | Uses PWM to output signals. |
| `analogReadResolution()`<br/>`analogWriteResolution()` | Selected board families have the capability of changing the resolution | All boards are capable of setting analog resolution. | Default resolution:<br/>Read - 10 bits<br/>Write - 8 bits<br/><br/>Maximum is 16 bits resolution. | |
| `useVDDIOH()`<br/>`useVDDIO()` | Not available | `useVDDIO(pin)` sets pin to 1.8v<br/>`useVDDIOH(pin)` sets pin to 3.3v<br/>Funtion returns 0 if success, -1 if error. | Default I/O voltage on most pins is 3.3v |