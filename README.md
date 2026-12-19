# FlatFlap V2 ASCOM Driver

An ASCOM CoverCalibrator driver for the TriStar Observatory FlatFlap V2 motorized telescope cover and flat-field calibration panel.

The driver communicates with the FlatFlap V2 controller over a network connection using its HTTP API.

## Features

- ASCOM CoverCalibrator V2 interface
- Asynchronous cover opening and closing
- Cover position and movement reporting
- Cover movement halt
- Independent calibration panel control
- Network-based communication
- Configurable hostname or IP address
- Optional ASCOM trace logging
- Support for 32-bit and 64-bit ASCOM clients

## Requirements

- Windows
- ASCOM Platform 7 or later
- FlatFlap V2 controller with HTTP status API support
- Network connectivity to the controller

## Installation

1. Download the installer from the [Releases](https://github.com/EorEquis/Flat-Flap-V2-ASCOM-Driver/releases) page.
2. Run the installer.
3. Select **TriStar Observatory FlatFlap V2** as the CoverCalibrator device in your imaging application.
4. Open the driver properties.
5. Enter the hostname or IP address of your FlatFlap V2 controller.
6. Connect to the device.

## Configuration

| Setting | Description |
| --- | --- |
| Host / IP | Hostname or IP address of the FlatFlap V2 controller. Defaults to `flatflap`. |
| Trace | Enables ASCOM trace logging for troubleshooting. |

## Calibration Panel

The FlatFlap V2 uses an electroluminescent calibration panel with binary brightness control.

- Maximum brightness: 1
- Brightness 0: Panel off
- Brightness 1: Panel on

Cover and calibration panel operation are independent.

## Validation

Version 1.0.0 has been tested against physical FlatFlap V2 hardware using NINA and ASCOM Conform Universal (ConformU).

Conformance testing completed with:

- 0 errors
- 0 warnings
- 0 issues

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Driver not listed | Verify ASCOM Platform 7 and the driver are installed. |
| Unable to connect | Verify controller power, network connectivity and the configured hostname or IP address. |
| Controller communication error | Verify the controller's web interface is accessible. |
| Cover or panel does not respond | Test operation directly through the controller's web interface. |
| Unexpected driver behavior | Enable trace logging and review the ASCOM logs. |

## Related Projects

- [FlatFlap V2 - Hardware and Firmware](https://github.com/EorEquis/Flat-Flap-V2)
- [ASCOM Standards](https://ascom-standards.org/)

## Support

Report driver issues through the GitHub [Issues](https://github.com/EorEquis/Flat-Flap-V2-ASCOM-Driver/issues) page.

## Author

Mostly ChatGPT because I was feeling lazy af.
[TriStar Observatory](https://tristarobservatory.com)
