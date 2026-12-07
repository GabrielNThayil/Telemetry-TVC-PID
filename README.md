# Telemetry PID Gimbal (Arduino)

[![compile](https://github.com/GabrielNThayil/Telemetry-TVC-PID/actions/workflows/compile.yml/badge.svg)](https://github.com/GabrielNThayil/Telemetry-TVC-PID/actions/workflows/compile.yml)

An Arduino Uno sketch that combines an MPU6050 motion sensor, a DHT22 temperature/humidity sensor and an
SG90 servo with a PID controller, and streams everything as JSON telemetry over serial. Built and run in the
[Wokwi](https://wokwi.com) simulator. The name comes from thrust-vector control (TVC), where a servo
gimbal keeps a rocket motor pointed the right way.

## Hardware

| Part | Pin |
|---|---|
| Arduino Uno | |
| MPU6050 accelerometer/gyro (I2C) | SDA → A4, SCL → A5 |
| DHT22 temperature/humidity | data → D2 |
| SG90 servo | signal → D9 |

The full wiring is in [`diagram.json`](diagram.json) (Wokwi format).

## How it works

Every 500 ms the loop:

1. Reads temperature and humidity from the DHT22.
2. Reads acceleration from the MPU6050 and computes the pitch angle:
   `pitch = atan2(-ax, sqrt(ay² + az²))`.
3. Runs a PID controller (Kp = 2.0, Ki = 0.1, Kd = 1.0) that drives a pitch value toward a setpoint of 0°.
4. Maps that pitch (-45° to 45°) to a servo angle (0° to 180°) and moves the servo.
5. Prints a JSON line, plus the raw sensor pitch and acceleration for debugging.

In this version the PID loop runs against a **simulated pitch** that starts at 10°, so the controller's
step response (overshoot and settling) can be watched in the simulator without physically tilting the
board. The measured MPU6050 pitch is computed and printed alongside it. Feeding the measured pitch into
the loop, so the servo actively counters real tilt, is the next step.

## Telemetry output

```json
{"temp":24.00, "humidity":58.90, "pitch":9.12, "servo":108}
```
```
Sensor Pitch: -2.04
ax: -0.35, ay: 1.33, az: 9.81
```

## Run it

**In Wokwi:** create a new Arduino Uno project and paste in `Telemetry-TVC-PID.ino`, `diagram.json` and
`libraries.txt`, then start the simulation and open the serial monitor.

**On real hardware:** wire it as in the table above, install the libraries below from the Arduino Library
Manager, and upload `Telemetry-TVC-PID.ino`. Serial monitor at 9600 baud.

Libraries (also in [`libraries.txt`](libraries.txt)): DHT sensor library, Adafruit MPU6050,
Adafruit Unified Sensor, Servo.

## License

MIT, see [LICENSE](LICENSE).
