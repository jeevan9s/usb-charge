# Firmware

**Status:** In development.

The firmware is being developed with the STM32 HAL in VS Code through PlatformIO. The documented firmware functions are battery-status and motion-based indication.

| Function | Documented implementation |
|---|---|
| Battery monitoring | Reads from the `MAX17048` over I2C |
| Motion sensing | Uses the `LSM6DS3` over I2C |
| Status indication | Addressable `WS2182B` RGB LED |
| Programming | SWD |

Documentation will follow the development of firmware.
