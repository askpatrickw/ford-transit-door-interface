## ADDED Requirements

### Requirement: ESP32-POE-ISO Board Configuration
The ESPHome configuration SHALL be updated to support ESP32-POE-ISO hardware platform with appropriate board settings and GPIO definitions.

#### Scenario: Board Platform Definition
- **WHEN** ESPHome compiles firmware for ESP32-POE-ISO
- **THEN** configuration SHALL specify correct board type and ESP-IDF framework settings for Olimex ESP32-POE-ISO

#### Scenario: GPIO Pin Mapping
- **WHEN** ESPHome configures hardware interfaces
- **THEN** configuration SHALL map door inputs to GPIO36, GPIO39, GPIO34, GPIO35 and relay outputs to GPIO32, GPIO33

### Requirement: Ethernet Network Configuration
The ESPHome configuration SHALL replace Wi-Fi settings with Ethernet configuration using LAN8720 PHY and static IP assignment.

#### Scenario: Ethernet PHY Setup
- **WHEN** device initializes network interface
- **THEN** ESPHome SHALL configure LAN8720 PHY with correct pin assignments: MDC(GPIO23), MDIO(GPIO18), CLK_MODE(GPIO17), PHY_ADDR(0), POWER_PIN(GPIO12)

#### Scenario: Static IP Configuration
- **WHEN** device connects to van network
- **THEN** ESPHome SHALL use static IP configuration with configurable address (default 10.0.1.100), gateway, and subnet settings

#### Scenario: Network Fallback Removal
- **WHEN** ESPHome configuration is updated for Ethernet-only operation
- **THEN** Wi-Fi access point and captive portal configurations SHALL be removed as they are not applicable to wired connectivity

### Requirement: Binary Sensor Configuration
The ESPHome configuration SHALL define binary sensors for door monitoring with appropriate device classes and filtering.

#### Scenario: Door Sensor Definition
- **WHEN** ESPHome initializes door monitoring
- **THEN** configuration SHALL create binary sensors with "door" device class for each door (driver, passenger, sliding, cargo)

#### Scenario: Signal Filtering
- **WHEN** door sensors are configured
- **THEN** configuration SHALL implement 10ms delayed_on_off filter for each door input to prevent noise-induced false triggers

#### Scenario: Inverted Logic Support
- **WHEN** sliding door sensor (GPIO34) is configured
- **THEN** configuration SHALL set inverted=True to correctly interpret Ford Transit signal polarity

### Requirement: Switch and Button Configuration
The ESPHome configuration SHALL define switches and buttons for lock/unlock control with proper timing and safety interlocks.

#### Scenario: Relay Switch Configuration
- **WHEN** lock/unlock switches are defined
- **THEN** configuration SHALL set switches as internal=True with ALWAYS_OFF restore mode to prevent unintended activation on boot

#### Scenario: Momentary Pulse Timing
- **WHEN** lock or unlock switch activates
- **THEN** configuration SHALL implement automatic 500ms delay followed by switch turn-off to create proper momentary pulse

#### Scenario: User Button Interface
- **WHEN** Home Assistant user interface is configured
- **THEN** configuration SHALL provide template buttons for "Lock Doors" and "Unlock Doors" that trigger corresponding internal switches

### Requirement: Diagnostic and Logging Configuration
The ESPHome configuration SHALL include diagnostic sensors and logging for troubleshooting and monitoring.

#### Scenario: State Change Logging
- **WHEN** door state changes occur
- **THEN** configuration SHALL log door open/close events with timestamps for troubleshooting and audit purposes

#### Scenario: Command Execution Logging
- **WHEN** lock/unlock commands execute
- **THEN** configuration SHALL log "Doors Locked!" and "Doors Unlocked!" messages for operational confirmation