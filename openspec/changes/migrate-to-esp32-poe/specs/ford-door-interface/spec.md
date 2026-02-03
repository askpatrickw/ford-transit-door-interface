## ADDED Requirements

### Requirement: Door State Monitoring
The device SHALL monitor all four Ford Transit door states using ESP32-POE-ISO GPIO inputs connected to 43-pin High Spec Connector.

#### Scenario: Driver Door State Change
- **WHEN** driver door opens or closes
- **THEN** ESP32 GPIO36 SHALL detect state change and update Home Assistant binary sensor within 50ms

#### Scenario: Passenger Door State Change
- **WHEN** passenger door opens or closes  
- **THEN** ESP32 GPIO39 SHALL detect state change and update Home Assistant binary sensor within 50ms

#### Scenario: Sliding Door State Change
- **WHEN** sliding door opens or closes
- **THEN** ESP32 GPIO34 SHALL detect state change and update Home Assistant binary sensor within 50ms

#### Scenario: Cargo Doors State Change
- **WHEN** cargo doors open or close
- **THEN** ESP32 GPIO35 SHALL detect state change and update Home Assistant binary sensor within 50ms

### Requirement: Lock Control Commands
The device SHALL control Ford Transit lock/unlock functions using 3.3V compatible relay module connected to ESP32-POE-ISO GPIO outputs.

#### Scenario: Lock Command Execution
- **WHEN** Home Assistant sends lock command
- **THEN** ESP32 GPIO32 SHALL activate relay module channel 1 for exactly 500ms to trigger Ford lock signal (Gray/Yellow wire)

#### Scenario: Unlock Command Execution
- **WHEN** Home Assistant sends unlock command
- **THEN** ESP32 GPIO33 SHALL activate relay module channel 2 for exactly 500ms to trigger Ford unlock signal (Violet/Gray wire)

#### Scenario: Simultaneous Command Prevention
- **WHEN** lock or unlock command is already in progress
- **THEN** device SHALL reject additional lock/unlock commands until current operation completes

### Requirement: Signal Conditioning and Filtering
The device SHALL implement appropriate signal conditioning for reliable operation in automotive electrical environment.

#### Scenario: Input Debouncing
- **WHEN** door state inputs experience electrical noise or bouncing
- **THEN** ESP32 SHALL implement 10ms debounce filtering to prevent false state changes

#### Scenario: Inverted Signal Handling
- **WHEN** Ford door signals use inverted logic (sliding door GPIO38)
- **THEN** ESPHome configuration SHALL correctly interpret signal polarity for accurate state reporting

### Requirement: Ford Connector Integration
The device SHALL interface with Ford Transit 43-pin High Spec Connector using established wire color conventions and pin assignments.

#### Scenario: Wire Harness Connection
- **WHEN** device is connected to Ford 43-pin connector via wire harness
- **THEN** door inputs SHALL connect to correct colored wires: Green/Violet (driver), White (passenger), Yellow (sliding), Brown/Violet (cargo)

#### Scenario: Lock Output Connection
- **WHEN** relay outputs are wired to Ford lock control
- **THEN** lock signals SHALL connect to correct wires: Gray/Yellow (lock command), Violet/Gray (unlock command)