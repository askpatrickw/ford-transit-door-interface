## Why

The current Shelly Plus RGBW PM approach requires complex automotive power management (house battery integration) and lacks galvanic isolation from Ford Transit's electrical system. Using existing POE infrastructure eliminates power supply complications while providing 3000VDC isolation and industrial-grade reliability (-40°C to +85°C) through a single Ethernet cable.

## What Changes

- **BREAKING**: Replace Shelly Plus RGBW PM hardware with ESP32-POE-ISO board
- **BREAKING**: Change from Wi-Fi connectivity to wired Ethernet with POE power
- Update ESPHome configuration for new GPIO pin assignments and board type
- Modify installation process to use single Ethernet cable instead of separate power and Wi-Fi setup
- Add galvanic isolation protection for automotive electrical environment
- Enable expansion capabilities through additional available GPIO pins
- Update documentation and wiring diagrams for new hardware approach

## Capabilities

### New Capabilities
- `poe-power-management`: POE power delivery and management for automotive IoT device
- `galvanic-isolation`: 3000VDC isolation between automotive systems and network infrastructure
- `industrial-environmental`: Operation in automotive temperature and vibration environment (-40°C to +85°C)
- `ethernet-backbone-integration`: Wired Ethernet connectivity for reliable van network infrastructure

### Modified Capabilities
- `ford-door-interface`: Updated GPIO pin assignments for ESP32-POE-ISO board compatibility
- `esphome-configuration`: Board-specific configuration changes for POE-enabled ESP32

## Impact

- **Hardware**: Complete replacement of Shelly device with ESP32-POE-ISO
- **Power Infrastructure**: Elimination of house battery power requirement, dependency on POE switch
- **Network Architecture**: Migration from Wi-Fi client to wired Ethernet endpoint
- **Installation Process**: Simplified single-cable installation vs separate power/data connections
- **ESPHome Config**: Pin mappings, board type, and network configuration updates
- **Documentation**: Installation guide, wiring diagrams, and troubleshooting procedures
- **Future Expansion**: Additional GPIO availability enables engine monitoring and sensor expansion