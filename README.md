# HomEvap cooler integration into Home Assistant via ESP32 + Modbus

## Goal

Read the HomEvap's temperatures, humidities, and states in Home Assistant, and control on/off plus the temperature setpoints through an ESP32 that talks to the HomEvap cooler over Modbus and reports back to Home Assistant through the ESPHome native API.

## Chain overview

The HomEvap has no WiFi and no native integration. It exposes its data over Modbus RTU (Remote Terminal Unit) on an RS-485 link, through connector Tb1 (A, B) on its main board. The full chain is: HomEvap → MAX485 module → ESP32 (ESPHome) → WiFi → Home Assistant.

## Hardware

- One ESP32 board.
- One RUIZHI MAX485 converter module (TTL to RS-485, MAX485 chip at 5 V, no automatic direction control).

## Wiring

### ESP32 to MAX485

| ESP32 | RUIZHI MAX485 | Role |
|-------|---------------|------|
| GPIO17 (TX) | DI (Driver Input) | Data sent by the ESP32 |
| GPIO16 (RX) | RO (Receiver Output) | Data received by the ESP32 |
| GPIO4 | DE + RE tied together | Transmit/receive switching |
| GND | GND | Common ground |
| 3V3 | VCC | Power (see warning below) |

The RUIZHI module has no automatic direction control: its DE (Driver Enable) and RE (Receiver Enable) pins must be driven. They are tied to a single GPIO, which ESPHome handles through `flow_control_pin`. GPIO low = receive, GPIO high = transmit.

### Power warning (5 V vs 3.3 V)

The RUIZHI datasheet confirms an original 5 V MAX485 chip. Powered at 5 V, its RO output sends a signal at roughly 5 V toward GPIO16, but the ESP32 inputs are not 5 V tolerant. Two clean options:

1. Power VCC at 3V3. At 9600 baud over a short wire, the module generally works fine, and RO becomes ESP32 compatible. This is the option used here.
2. Keep 5 V and add a voltage divider on RO (1 kΩ between RO and GPIO16, 2 kΩ between GPIO16 and GND).

### MAX485 to HomEvap (Tb1 connector)

| MAX485 | HomEvap Tb1 |
|--------|-------------|
| A | A |
| B | B |

Important: the A/B convention varies between manufacturers. If there is no response, swap A and B (harmless to the hardware).

### Ground and signal reference

The Tb1 connector has no ground terminal on the HomEvap cooler. RS-485 needs a common voltage reference: the MAX485 common-mode range runs from about -7 V to +12 V, and beyond that the receiver drops out. On a short single-device link, the A/B pair alone often works but stays marginal. 

If partial or corrupted frames appear, bring in a reference by tying the MAX485 ground to a low-voltage 0V point (SELV, Safety Extra-Low Voltage) on the HomEvap board, with the unit unplugged from mains, ideally through a resistor of about 100 Ω. The most robust fix if the problem persists is a galvanically isolated RS-485 module.

## HomEvap configuration (dipswitches)

On the main board:

- DS2.8 ON to enable Modbus. Without it, the HomEvap ignores all traffic and stays silent.
- Slave address set in binary by DS2.1 to DS2.7 (DS2.1 = 1, DS2.2 = 2, DS2.3 = 4, and so on). Address used here: 1 (DS2.1 alone ON).
- Never leave DS2.1 to DS2.7 all OFF: address 0 is the Modbus broadcast address, to which no device replies individually.

Serial framing: factory default is 8 data bits, no parity, 2 stop bits (8N2), AutoBaud. This setup runs at 9600 baud, 8N1 (`stop_bits: 1`). If the ESP32 reads nothing, try `stop_bits: 2`.

## Modbus register map used

Refer to the YAML mapping which is self-explanatory. Source: official HomEvap register table (https://www.aerismos.gr/images/products/p-255-2960.pdf). 

All temperatures and humidities use a factor of 10: real value = register / 10, so multiply the register by 0.1. All registers are holding registers (function 03 to read, 06 to write).

The SHC80 is documented in the HomEvap installation manual as mounted in the duct after the cooler, which makes it the reference "after matrix" measurement. The position of the T2 and T3 temperature probes is still somewhat unclear. 

## ESPHome configuration

### Serial bus and Modbus

UART on GPIO17 (TX) and GPIO16 (RX). The `modbus` component uses `flow_control_pin: GPIO4` (required with the MAX485 that has no automatic direction control).

### Throttling

When the number of commands grows, the bus can become unstable, so agressive throttling was put in place. 

Two `modbus_controller` instances share the same address `0x01` but run at different rates, to ease the load on the bus:

- `homevap_fast`, every 15 s: temperatures, humidities, PID demands.
- `homevap_slow`, every 10 min: setpoints, commands, alarms and states.

Each has `command_throttle: 200ms` (minimum gap between two requests) and `max_cmd_retries: 2`. 

### Exposed entities

- `sensor`: temperatures and humidities (duct, room), three PID demands.
- `binary_sensor`: all alarms and states, with `device_class: problem`.
- `number` "Room temperature setpoint": writes `0x2C`.
- `select` "Mode": writes register `0x58` (Auto / Humidify / Cool / Off).
- `switch` "Cooler": template switch that toggles the mode between Cool (on) and Off (off).
- `switch` "Acknowledge service alarm": writes bit b1 of `0x53` to clear the service alarm (the SERVIC code).

NB: for the `Room temperature setpoint`, the ESPHome `number` component applies `multiply` on write but not on read (known bug, https://github.com/esphome/issues/issues/2827), which would display a value 10 times too large. So a read `lambda` (`return x * 0.1;`) and a write `write_lambda` that pushes the value times 10 into the register are used.


## Commissioning

1. Set the dipswitches: DS2.8 ON, DS2.1 ON (address 1).
2. Wire ESP32, MAX485, and Tb1 per the tables above, powering the MAX485 at 3V3.
3. Fill in WiFi credentials (`secrets.yaml`), flash the firmware onto the ESP32.
4. Confirm the ESP32 joins WiFi and gets an IP (here 192.168.0.121).
5. Open the LOGS view at `level: VERBOSE` and watch the Modbus exchanges.
6. If there is no response: check DS2.8, the address, the serial framing, then swap A/B.
7. Once communication is established, confirm values are coming in and test on/off via the `select` or the `switch`.

## Troubleshooting

Web interface available (see hostname, username and password in the configuration).

Debug can also be accessed from a CLI: 

```
esphome logs ~/path/to/-1-cha-homevap-cooler.yaml --device 192.168.0.XXX 
```

| Symptom | Identified cause | Fix |
|---------|------------------|-----|
| No communication, total silence | A/B inversion on the bus | Swap A and B on Tb1 (the actual cause here) |
| `no response received` | Modbus disabled, wrong address, A/B, or serial framing | Check DS2.8 ON, address DS2.1-2.7, try 8N2 |
| `Clearing buffer ... partial response timeout` | CPU load (web_server v3 plus many entities), marginal ground reference, or polling too aggressive | Slow down (`command_throttle`, longer `update_interval`), split into two controllers, check the ground |

## Open points

- Confirm physically which RTD sensor (T2 or T3) sits upstream of the matrix. The "before / after matrix" labels in the YAML are provisional.
- Long-term electrical stability: watch for partial-frame errors coming back, which would point to the ground reference.

## References

- Official HomEvap Modbus register table: https://www.aerismos.gr/images/products/p-255-2960.pdf
