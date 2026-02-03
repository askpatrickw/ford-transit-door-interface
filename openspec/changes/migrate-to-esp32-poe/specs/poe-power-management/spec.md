## ADDED Requirements

### Requirement: POE Power Delivery
The ESP32-POE-ISO device SHALL receive all operational power exclusively through IEEE 802.3af Power over Ethernet, eliminating automotive power connections.

#### Scenario: Normal Operation
- **WHEN** the device is connected to a POE-enabled Ethernet port
- **THEN** the ESP32-POE-ISO SHALL boot and operate normally without requiring any additional power connections

#### Scenario: Insufficient POE Power
- **WHEN** the POE switch cannot provide adequate power (< 15.4W)
- **THEN** the device SHALL fail to boot or operate erratically

### Requirement: Power Consumption Management
The device SHALL operate within POE power budget constraints, consuming no more than 12.95W (IEEE 802.3af Class 3 limit).

#### Scenario: Maximum Load Operation
- **WHEN** all ESP32 peripherals are active (WiFi, Ethernet, GPIO, relays)
- **THEN** total power consumption SHALL remain under 12.95W

#### Scenario: Power Monitoring
- **WHEN** device is operating normally
- **THEN** ESP32 SHALL report power supply voltage and operational status to Home Assistant

### Requirement: Automotive Power Independence
The device SHALL NOT require any connection to vehicle electrical system for power, eliminating battery drain concerns.

#### Scenario: Vehicle Power Off
- **WHEN** Ford Transit engine and house battery systems are off
- **THEN** the door interface device SHALL continue operating normally via POE power

#### Scenario: House Battery Disconnected
- **WHEN** house battery is disconnected for maintenance
- **THEN** the door interface device SHALL maintain full functionality