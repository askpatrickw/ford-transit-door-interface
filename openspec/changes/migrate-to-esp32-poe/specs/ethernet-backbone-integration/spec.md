## ADDED Requirements

### Requirement: Wired Ethernet Connectivity
The device SHALL connect to van network infrastructure via standard Ethernet using the ESP32-POE-ISO built-in LAN8720 PHY.

#### Scenario: Network Connection Establishment
- **WHEN** device boots and Ethernet cable is connected to POE switch
- **THEN** device SHALL establish 100Mbps full-duplex link and obtain network connectivity

#### Scenario: Network Reliability
- **WHEN** device operates for extended periods
- **THEN** Ethernet connection SHALL remain stable without requiring periodic reconnection or intervention

### Requirement: Static IP Configuration
The device SHALL use static IP address assignment for predictable network access and Home Assistant integration.

#### Scenario: IP Address Assignment
- **WHEN** device boots on van network
- **THEN** device SHALL configure static IP address as specified in ESPHome configuration (e.g., 10.0.1.100)

#### Scenario: Network Conflict Avoidance
- **WHEN** device attempts to use configured static IP
- **THEN** IP address SHALL not conflict with other van network devices (router, cameras, access points)

### Requirement: Home Assistant Discovery
The device SHALL be discoverable by Home Assistant via ESPHome API over the Ethernet backbone connection.

#### Scenario: Device Discovery
- **WHEN** device boots with valid network configuration
- **THEN** Home Assistant SHALL automatically discover the device within 60 seconds

#### Scenario: API Connectivity
- **WHEN** Home Assistant connects to device
- **THEN** ESPHome API SHALL provide real-time access to door sensors and lock controls with <100ms latency

### Requirement: Network Diagnostics
The device SHALL provide network connectivity status and diagnostics accessible through Home Assistant.

#### Scenario: Connection Status Reporting
- **WHEN** device is operational
- **THEN** device SHALL report Ethernet link status, IP configuration, and signal quality to Home Assistant

#### Scenario: Network Troubleshooting
- **WHEN** network connectivity issues occur
- **THEN** device SHALL log diagnostic information accessible via ESPHome logs and Home Assistant