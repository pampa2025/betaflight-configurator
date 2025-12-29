# Betaflight Integration Memo

## Overview
This document summarizes the findings from analyzing the Betaflight Configurator codebase for the purpose of integrating drone communication into a React project. The core communication relies on the **MSP (MultiWii Serial Protocol)** over a serial connection (USB/Web Serial).

## 1. Project Structure Analysis
The Configurator is a Vue.js application, but the core logic is separated into JavaScript modules that can be ported.

-   **Transport Layer**: `src/js/protocols/`
    -   Handles the physical connection (WebSerial, Bluetooth, TCP).
    -   **Key File**: [WebSerial.js](src/js/protocols/WebSerial.js) - Uses the browser's `navigator.serial` API.
-   **Protocol Layer**: `src/js/msp/`
    -   Handles parsing and encoding of data packets.
    -   **Key File**: [MSPHelper.js](src/js/msp/MSPHelper.js) - Contains the logic for parsing specific command payloads (e.g., extracting Roll/Pitch from a data buffer).
    -   **Key File**: [MSPCodes.js](src/js/msp/MSPCodes.js) - Constants for all command IDs.
    -   **Key File**: [msp.js](src/js/msp.js) - The low-level state machine that reads bytes and assembles them into packets.

## 2. MSP Protocol Details
The protocol uses a request-response model.
-   **Header**: `$M<` (V1) or `$X<` (V2)
-   **Direction**: `<` (to flight controller) or `>` (from flight controller)
-   **Payload**: Binary data (Little Endian)

### Key Read Commands (Telemetry)
| Command | ID | Description | Key Data Fields |
| :--- | :--- | :--- | :--- |
| `MSP_STATUS` | 101 | System State | Cycle time, I2C errors, Flight Mode flags |
| `MSP_ATTITUDE` | 108 | Orientation | Roll (deg*10), Pitch (deg*10), Yaw (deg) |
| `MSP_ALTITUDE` | 109 | Height | Altitude in cm |
| `MSP_ANALOG` | 110 | Power | Voltage, Amperage, RSSI, mAh Drawn |
| `MSP_RC` | 105 | Radio Input | Channels 1-8 (Roll, Pitch, Throttle, Yaw, Aux...) |
| `MSP_RAW_GPS` | 106 | GPS Data | Lat, Lon, Fix Status, Satalites |

### Key Set Commands (Control)
| Command | ID | Description |
| :--- | :--- | :--- |
| `MSP_SET_PID` | 202 | Set P-I-D tuning constants |
| `MSP_SET_RC_TUNING` | 204 | Set RC Rates and Expos |
| `MSP_ACC_CALIBRATION` | 205 | Trigger Accelerometer Calibration |
| `MSP_SET_RAW_RC` | 200 | Override RC channels (Virtual Stick) |
| `MSP_EEPROM_WRITE` | 250 | **Save Settings** (Must be called to persist changes) |

## 3. Integration Strategy for React

### A. The Parser (`MSPParser.js`)
A standalone class is required to handle the binary stream. It should:
1.  Implement a state machine to detect packet start (`$`).
2.  Read the header to determine version (V1/V2) and payload length.
3.  Verify Checksum (XOR for V1, CRC8 for V2).
4.  Emit complete packets to the application.

### B. The Hook (`useBetaflight.js`)
A custom React hook is the best way to manage the lifecycle.
1.  **Connect**: Call `navigator.serial.requestPort()` and `port.open({ baudRate: 115200 })`.
2.  **Read Loop**: Continuously read from `port.readable` and feed data to the Parser.
3.  **Write**: Expose a `sendMSP(code, data)` function that encodes the packet and writes to `port.writable`.

### C. Implementation Notes
-   **Endianness**: MSP uses **Little Endian** for multi-byte numbers. When parsing `Uint16` or `Float`, ensure you read it correctly (e.g., `dataView.getUint16(0, true)`).
-   **Scaling**: Many values are integers scaled by 10 or 100.
    -   *Example*: A voltage of `126` usually means `12.6V`.
    -   *Example*: An angle of `455` usually means `45.5` degrees.
-   **Timing**: Do not flood the serial port. Use a polling interval (e.g., 50ms-100ms) for telemetry requests like Attitude or Status.

## 4. Code References
-   **Command IDs**: [MSPCodes.js](src/js/msp/MSPCodes.js)
-   **Data Parsing Logic**: [MSPHelper.js](src/js/msp/MSPHelper.js)
-   **Low-Level Protocol**: [msp.js](src/js/msp.js)
