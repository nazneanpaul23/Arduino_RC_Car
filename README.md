# Arduino_Car
# Arduino RC Car

A small car made with an Arduino UNO and an L298N motor driver.
You drive it with an IR remote control.

The car can:

- drive forward and backward
- turn left and right
- turn the headlights on and off
- use left and right turn signals (with a "tick-tock" sound)
- show the battery level on an LCD screen
- stop and back up by itself when something is too close (HC-SR04 sensor)
- drive by itself in automatic mode

## Videos and pictures

- `clip_masina_full.mp4` - the car driving
- `hardware_car.mp4` - the hardware up close
- `Previzualizare_breadboard.png` - breadboard view
- `Previzualizare_schematic.png` - schematic
- `Previzualizare_pcb.png` - PCB view
- `Schema_Masina.fzz` - full project file (open it with [Fritzing](https://fritzing.org/))

## Remote control buttons

| Button | What it does |
|--------|--------------|
| UP | Drive forward (hold the button) |
| DOWN | Drive backward (hold the button) |
| LEFT | Turn the wheels left and drive |
| RIGHT | Turn the wheels right and drive |
| OK | Headlights on / off |
| 1 | Left turn signal on / off |
| 2 | Right turn signal on / off |
| 3 | Turn mode 3: LEFT / RIGHT turn while driving **forward** (default) |
| 4 | Turn mode 4: LEFT / RIGHT turn while driving **backward** |
| 5 | Obstacle sensor on / off (it is ON when the car starts) |
| 0 | Automatic mode on / off |

The car moves only while you hold a driving button. When you let go, it stops.

### Obstacle sensor (button 5)

When the sensor is on and something is closer than **5 cm** in front of the car:

1. The car backs up by itself, so it does not hit the object.
2. The buzzer beeps fast.
3. The LCD shows `ATENTIE OBSTACOL` (warning, obstacle) and the distance.
4. The car will not drive forward again until the object is more than 15 cm away.
   You can still drive backward.

### Automatic mode (button 0)

The car waits 1.5 seconds (the buzzer beeps), then drives forward by itself.
When something is closer than 25 cm, it backs up, turns, and keeps going.
Press any driving button (or 0 again) to go back to manual mode.

## Parts

| Part | Quantity |
|------|----------|
| Arduino UNO R3 | 1 |
| L298N motor driver | 1 |
| DC motor (2 for driving, 1 for steering) | 3 |
| HC-SR04 ultrasonic sensor | 1 |
| IR receiver + IR remote | 1 |
| LCD 1602 with I2C | 1 |
| LM2596 DC-DC step-down | 1 |
| Piezo buzzer | 1 |
| Yellow LED | 2 |
| 220 Ohm resistor | 4 |
| 10k resistor | 2 |
| 18650 battery | 2 |

The full list is in `Components_Car.csv`.

## Pins

| Pin | Connected to |
|-----|--------------|
| D5 | L298N ENA (driving motor speed) |
| D4, D7 | L298N IN1, IN2 (driving motor) |
| A3 | L298N ENB (steering motor) |
| D3, D8 | L298N IN3, IN4 (steering motor) |
| D2 | IR receiver |
| D6 | Buzzer |
| D13 | Headlights |
| A2 | Left turn signal |
| D9 | Right turn signal |
| D11 | HC-SR04 TRIG |
| D10 | HC-SR04 ECHO |
| A0 | Battery voltage (two 10k resistors) |
| A4, A5 | LCD (SDA, SCL) |

## How to upload the code

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. In **Library Manager**, install:
   - **IRremote** by Armin Joachimsmeyer (version 4.x)
   - **LiquidCrystal I2C** by Frank de Brabander
3. Make a folder named `RC_Car` and put the code from `cod_masina.txt` in a file named `RC_Car.ino`.
4. Open `RC_Car.ino`, choose **Arduino UNO**, and click **Upload**.

## Control from the computer (optional)

Open the Serial Monitor at **115200** baud. You can type:

| Key | What it does |
|-----|--------------|
| w / s | Forward / backward |
| a / d | Turn left / right |
| x or space | Stop |
| o | Headlights |
| 1 2 3 4 5 0 | Same as the remote buttons |
| b | Help to set up the battery reading |
| u | Show every distance reading from the sensor |
| h | Show help |

## Settings you can change

At the top of the code you can change things like:

- `SPEED_MANUAL`, `SPEED_TURN`, `SPEED_AUTO` - how fast the car goes
- `OBST_STOP_CM` - how close an object can be before the car backs up (5 cm)
- `FWD_IN1_HIGH` - set it to `true` if the car drives the wrong way
- `STEER_LEFT_IN3_HIGH` - change it if left and right are swapped
- `DIV_RATIO` - battery reading setup (press `b` in the Serial Monitor for help)
