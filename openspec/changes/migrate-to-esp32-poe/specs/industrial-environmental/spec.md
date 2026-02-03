## ADDED Requirements

### Requirement: Extended Temperature Range
The ESP32-POE-ISO device SHALL operate reliably in automotive temperature environment from -40°C to +85°C using industrial-grade components.

#### Scenario: Cold Weather Operation
- **WHEN** ambient temperature drops to -40°C (extreme winter conditions)
- **THEN** the device SHALL boot, maintain network connectivity, and respond to door/lock commands normally

#### Scenario: High Temperature Operation
- **WHEN** ambient temperature reaches +85°C (summer dashboard/engine bay exposure)
- **THEN** the device SHALL continue operating without thermal shutdown or performance degradation

#### Scenario: Temperature Cycling
- **WHEN** device experiences repeated temperature cycles from cold to hot
- **THEN** solder joints, components, and PCB SHALL maintain integrity without failure

### Requirement: Vibration Resistance
The device and relay module SHALL withstand automotive vibration environment without mechanical or electrical failure.

#### Scenario: Road Vibration
- **WHEN** vehicle experiences normal road vibration and bumps during driving
- **THEN** all electrical connections and relay contacts SHALL remain secure and functional

#### Scenario: Off-Road Operation
- **WHEN** vehicle operates on rough terrain with elevated vibration levels
- **THEN** the device SHALL not experience false triggering or connection loosening

### Requirement: Mounting and Installation
The device SHALL be mountable in behind-dashboard location with appropriate strain relief and environmental protection.

#### Scenario: Installation Security
- **WHEN** device is mounted behind Ford Transit dashboard
- **THEN** mounting SHALL prevent movement during normal vehicle operation and provide access for maintenance

#### Scenario: Cable Management
- **WHEN** Ethernet cable is routed from POE switch to device location
- **THEN** cable routing SHALL include strain relief and protection from automotive environment