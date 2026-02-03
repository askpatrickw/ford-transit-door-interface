## 1. Hardware Procurement and Preparation

- [ ] 1.1 Source ESP32-POE-ISO board (recommend -IND variant for -40°C to +85°C temperature rating)
- [ ] 1.2 Source 3.3V compatible 2-channel optocoupled relay module with automotive specifications
- [ ] 1.3 Verify relay module input voltage compatibility with 3.3V ESP32 GPIO logic levels
- [ ] 1.4 Prepare automotive-grade Cat6 Ethernet cable with appropriate length for installation route
- [ ] 1.5 Configure POE switch port assignment and document network IP addressing plan
- [ ] 1.6 Gather required tools: multimeter, wire strippers, screwdrivers, crimpers, strain relief components

## 2. ESPHome Configuration Development

- [ ] 2.1 Create new ESPHome configuration file for ESP32-POE-ISO based on existing transit-door-interface.yaml
- [ ] 2.2 Update board configuration to esp32-poe-iso with ESP-IDF framework type
- [ ] 2.3 Replace wifi section with ethernet configuration using LAN8720 PHY settings
- [ ] 2.4 Configure static IP address assignment for van network (e.g., 10.0.1.100)
- [ ] 2.5 Update GPIO pin assignments: inputs to GPIO36/39/34/35, outputs to GPIO32/33
- [ ] 2.6 Set GPIO34 (sliding door) to inverted=True for correct Ford signal polarity
- [ ] 2.7 Configure binary sensors with "door" device class and 10ms delayed_on_off filters
- [ ] 2.8 Configure switches with internal=True, ALWAYS_OFF restore mode, and 500ms momentary pulse logic
- [ ] 2.9 Add template buttons for user interface (Lock Doors, Unlock Doors)
- [ ] 2.10 Add diagnostic logging for door state changes and lock command execution
- [ ] 2.11 Remove Wi-Fi access point and captive portal configurations

## 3. Bench Testing and Validation

- [ ] 3.1 Compile ESPHome configuration and verify successful build without errors
- [ ] 3.2 Flash ESP32-POE-ISO device with new firmware via USB programming interface
- [ ] 3.3 Test POE power delivery using POE injector or switch on bench
- [ ] 3.4 Verify Ethernet connectivity and static IP assignment on test network
- [ ] 3.5 Test relay module triggering using 3.3V signals from ESP32 GPIO pins
- [ ] 3.6 Validate relay contact operation with multimeter (normally open/closed states)
- [ ] 3.7 Test 500ms momentary pulse timing using oscilloscope or timing measurement
- [ ] 3.8 Verify Home Assistant discovery and ESPHome API connectivity
- [ ] 3.9 Test all binary sensor inputs using simulated 12V door signals
- [ ] 3.10 Validate logging output for door state changes and lock commands

## 4. Integration Circuit Assembly

- [ ] 4.1 Plan and document wiring connections between ESP32-POE-ISO and relay module
- [ ] 4.2 Connect relay module power (VCC/GND) to ESP32-POE-ISO 3.3V supply
- [ ] 4.3 Wire relay module inputs (IN1/IN2) to ESP32 GPIO32/33 respectively
- [ ] 4.4 Prepare Ford 43-pin connector interface wiring according to color code specifications
- [ ] 4.5 Connect door sensor inputs: Green/Violet→GPIO36, White→GPIO39, Yellow→GPIO34, Brown/Violet→GPIO35
- [ ] 4.6 Wire relay outputs to Ford lock signals: COM1→Gray/Yellow(lock), COM2→Violet/Gray(unlock)
- [ ] 4.7 Implement proper strain relief for all cable connections
- [ ] 4.8 Test all connections with multimeter for continuity and correct polarity

## 5. Vehicle Installation and Testing

- [ ] 5.1 Power down existing Shelly system and document current configuration for rollback
- [ ] 5.2 Safely disconnect existing Shelly device from Ford 43-pin connector and power
- [ ] 5.3 Install ESP32-POE-ISO in behind-dashboard location with secure mounting
- [ ] 5.4 Route Ethernet cable from POE switch to device location with proper strain relief
- [ ] 5.5 Connect assembled device to Ford 43-pin connector via wire harness
- [ ] 5.6 Power up POE switch port and verify device boot and network connectivity
- [ ] 5.7 Test each door sensor by manually operating all four van doors (driver, passenger, sliding, cargo)
- [ ] 5.8 Verify door state changes appear correctly in Home Assistant within 50ms
- [ ] 5.9 Test lock command execution and verify 500ms pulse timing to Gray/Yellow wire
- [ ] 5.10 Test unlock command execution and verify 500ms pulse timing to Violet/Gray wire
- [ ] 5.11 Verify that lock/unlock commands actually operate Ford Transit door locks

## 6. Home Assistant Integration and Configuration

- [ ] 6.1 Confirm Home Assistant automatic discovery of new ESP32-POE-ISO device
- [ ] 6.2 Configure Home Assistant entities with appropriate friendly names and icons
- [ ] 6.3 Create automations for door state notifications and logging
- [ ] 6.4 Set up lock/unlock button controls in Home Assistant dashboard
- [ ] 6.5 Test all existing van automations continue to work with new device
- [ ] 6.6 Configure device diagnostics and monitoring in Home Assistant
- [ ] 6.7 Document device IP address and network configuration for future reference

## 7. System Validation and Documentation

- [ ] 7.1 Perform comprehensive end-to-end testing of all door sensors and lock controls
- [ ] 7.2 Validate device operation across temperature range during different weather conditions
- [ ] 7.3 Test system reliability during extended operation (24+ hours)
- [ ] 7.4 Verify POE power consumption remains within IEEE 802.3af limits (<12.95W)
- [ ] 7.5 Document final wiring configuration with photos and connection diagrams
- [ ] 7.6 Update project documentation with new hardware configuration
- [ ] 7.7 Create troubleshooting guide for common installation and configuration issues
- [ ] 7.8 Document rollback procedures to restore original Shelly configuration if needed
- [ ] 7.9 Test rollback procedure to ensure it works correctly
- [ ] 7.10 Archive original Shelly hardware and configuration for future reference