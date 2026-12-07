# Sensor Monitoring System

*[Română](README.ro.md)*

C++17 simulation of a multi-sensor monitoring system that generates noisy readings and triggers threshold-based fault detection.

## Simulated Sensors

| Sensor | Nominal Value | Alert Condition |
|---|---|---|
| MCU temperature | 70 °C | `< 20` or `> 95` |
| Power stage temp | 85 °C | `< 25` or `> 110` |
| Coolant pressure | 1013 hPa | `< 950` or `> 1080` |
| VCC 3.3V | 3.3 V | `< 3.0` or `> 3.6` |

The program runs for 50 timesteps, logs every reading, and reports threshold alerts.

## OOP Design

- `Sensor`: abstract base class declaring `read()` and `getUnit()`
- `TemperatureSensor`, `PressureSensor`, `VoltageMonitor`: derived sensor classes
- `DataLogger`: stores reading history and computes statistics
- `AlertSystem`: tracks threshold violations and fault alerts
- `SensorNetwork`: composes sensors, logger, and alert system to run the simulation

## Build & Run

```bash
mkdir build
cd build
cmake ..
cmake --build .
./SensorMonitoring
```

Or open and run directly in CLion.

## Output

![Output](screenshots/sensor_output.png)

Summary statistics after 50 timesteps and list of detected alerts.
