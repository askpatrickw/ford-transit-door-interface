## ADDED Requirements

### Requirement: High Voltage Isolation
The ESP32-POE-ISO device SHALL provide minimum 3000VDC galvanic isolation between automotive electrical system and network infrastructure.

#### Scenario: Automotive Electrical Fault
- **WHEN** Ford Transit electrical system experiences voltage spike or fault condition
- **THEN** the isolation barrier SHALL prevent damage to network equipment and maintain device operation

#### Scenario: Isolation Verification
- **WHEN** device is installed and operational
- **THEN** isolation resistance SHALL measure > 3000VDC using appropriate test equipment

### Requirement: Dual-Layer Isolation
The system SHALL implement two layers of isolation: board-level galvanic isolation and relay optocoupler isolation for maximum protection.

#### Scenario: Primary Isolation Failure
- **WHEN** ESP32-POE-ISO board isolation experiences degradation
- **THEN** relay module optocouplers SHALL provide secondary protection for output circuits

#### Scenario: Output Circuit Protection
- **WHEN** relay outputs are connected to Ford Transit lock control signals
- **THEN** optocoupler isolation SHALL protect ESP32 GPIO from automotive electrical transients

### Requirement: EMI and Noise Immunity
The isolated design SHALL protect against electromagnetic interference and electrical noise common in automotive environments.

#### Scenario: Engine Operation
- **WHEN** Ford Transit engine is running with alternator and ignition noise
- **THEN** the device SHALL maintain stable operation and communication without false triggering

#### Scenario: High Current Load Switching
- **WHEN** automotive systems switch high current loads (heaters, motors)
- **THEN** the isolated interface SHALL prevent noise coupling into network and control circuits