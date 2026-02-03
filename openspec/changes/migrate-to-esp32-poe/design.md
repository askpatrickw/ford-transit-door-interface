## Context

Currently using Shelly Plus RGBW PM (ESP32-based IoT device) connected to Ford Transit's 43-pin High Spec Connector for door monitoring and lock control. The system requires house battery power connection and Wi-Fi connectivity to Home Assistant. Installation involves complex power routing and potential van battery drain concerns.

**Current Architecture:**
```
Ford Transit ◄──► Shelly Plus RGBW PM ◄──Wi-Fi──► Home Assistant
(12V signals)     (ESP32 + breakout)    (wireless)
     │                    │
     └──── House Battery ──┘
```

**Constraints:**
- Must maintain compatibility with Ford Transit 43-pin High Spec Connector
- Home Assistant integration is non-negotiable requirement
- POE infrastructure already exists in van network
- Automotive environment: temperature extremes, vibration, electrical noise
- Must preserve existing door monitoring and lock control functionality

## Goals / Non-Goals

**Goals:**
- Eliminate automotive power supply complexity through POE
- Provide galvanic isolation between automotive and network systems
- Enable reliable wired connectivity vs Wi-Fi dependency
- Maintain all existing door/lock functionality with Home Assistant
- Support industrial automotive temperature range (-40°C to +85°C)
- Enable future expansion through additional available GPIO

**Non-Goals:**
- Changes to Ford Transit connector pinouts or wiring harness
- Modifications to Home Assistant configuration or automations
- Support for non-POE network infrastructure
- Backward compatibility with Shelly hardware

## Decisions

### Hardware Platform: ESP32-POE-ISO
**Decision**: Use Olimex ESP32-POE-ISO board as replacement for Shelly Plus RGBW PM

**Rationale:**
- 3000VDC galvanic isolation protects against automotive electrical noise/faults
- Industrial temperature rating (-40°C to +85°C with -IND variant)
- IEEE 802.3af POE compliance with 48V power input
- ESP32 core maintains ESPHome compatibility
- $25 cost comparable to Shelly Plus RGBW PM
- More available GPIO pins for expansion

**Alternatives Considered:**
- Raw ESP32 + POE hat: More complex, requires custom circuit design
- ESP32-POE (non-isolated): Lacks automotive-grade isolation protection
- Keep Shelly + POE injector: Doesn't solve power complexity or isolation

### Power Architecture: POE-Only
**Decision**: Eliminate all automotive power connections, use POE exclusively

**Rationale:**
- Eliminates 100mA constant draw from van electrical system
- No house battery dependency or complex DC-DC conversion
- Single cable installation reduces failure points
- POE switch provides centralized power management

**Alternatives Considered:**
- Hybrid POE + automotive backup: Added complexity without clear benefit
- Smart automotive power management: Still requires house battery integration

### GPIO Pin Mapping Strategy
**Decision**: Direct GPIO mapping with external MOSFET drivers for lock outputs

```
ESP32-POE-ISO Pinout:
Ford Transit Inputs (door sensors):
• Driver Door     → GPIO 36 (ADC1_CH0, input-only)
• Passenger Door  → GPIO 39 (ADC1_CH3, input-only)  
• Sliding Door    → GPIO 34 (ADC1_CH6, input-only)
• Cargo Doors     → GPIO 35 (ADC1_CH7, input-only)

Ford Transit Outputs (lock control):
• Lock Command    → GPIO 32 → Relay Module CH1 → Ford Gray/Yellow wire
• Unlock Command  → GPIO 33 → Relay Module CH2 → Ford Violet/Gray wire

Available for expansion:
• Engine monitoring, additional sensors: GPIO 25, 26, 27
• UEXT connector for modules
```

**Rationale:**
- Input-only GPIO pins (36, 39, 34, 35) provide better noise immunity for door sensors
- Standard GPIO pins (32, 33) for 3.3V logic output to relay module
- Maintains same electrical interface timing and behavior as Shelly approach

### Network Integration: Static IP Assignment
**Decision**: Configure ESP32-POE-ISO with static IP on existing van network

**ESPHome Configuration Changes:**
```yaml
# Replace wifi section with ethernet
ethernet:
  type: LAN8720
  mdc_pin: GPIO23
  mdio_pin: GPIO18
  clk_mode: GPIO17_OUT
  phy_addr: 0
  power_pin: GPIO12
  manual_ip:
    static_ip: 10.0.1.100  # Configurable for van network
    gateway: 10.0.1.1
    subnet: 255.255.255.0
```

### Output Drive Circuit Design
**Decision**: Use off-the-shelf 2-channel optocoupled relay module for automotive switching

```
ESP32 GPIO → 2-Channel Relay Module → Ford Lock Signals
             (built-in optocouplers)   (500ms pulse)
```

**Required Relay Module Specifications:**
- **Input Voltage**: 3.3V logic compatible (critical for ESP32-POE-ISO GPIO compatibility)
- **Relay Type**: SPDT (Single Pole Double Throw) or SPST-NO (Normally Open)
- **Isolation**: Built-in optocoupler isolation (minimum 2500V)
- **Contact Rating**: Minimum 10A at 12V DC (automotive load capacity)
- **Switching Speed**: <10ms response time for 500ms pulse timing
- **Operating Temperature**: -20°C to +70°C minimum (automotive environment)
- **Form Factor**: PCB module with terminal blocks or pin headers
- **Channel Count**: 2 channels for lock/unlock commands

**Connection Diagram:**
```
ESP32-POE-ISO          Relay Module           Ford Transit
GPIO32 ──────────────► IN1 (Lock)                   
GPIO33 ──────────────► IN2 (Unlock)
3.3V ─────────────────► VCC
GND ──────────────────► GND
                       COM1 ──────────────► Gray/Yellow (Lock Signal)
                       NO1 ───────────────► Vehicle GND
                       COM2 ──────────────► Violet/Gray (Unlock Signal)  
                       NO2 ───────────────► Vehicle GND
```

**Rationale:**
- Off-the-shelf reliability vs custom circuit assembly
- Built-in optocoupler isolation adds protection beyond ESP32-POE-ISO galvanic isolation
- Automotive-grade switching capacity for Ford lock control signals
- Standard industrial component with proven track record
- Eliminates custom PCB design and component sourcing complexity
- Easy field replacement if failure occurs

## Risks / Trade-offs

**[Risk] POE switch failure disables door monitoring** → Mitigation: Document POE switch as critical infrastructure, include in van maintenance procedures

**[Risk] Ethernet cable damage in automotive environment** → Mitigation: Use automotive-grade Cat6 cable with proper routing and strain relief

**[Risk] ESP32-POE-ISO availability/sourcing** → Mitigation: Order multiple units, document fallback to ESP32-POE (non-isolated) if necessary

**[Risk] Relay module compatibility** → Mitigation: Specify exact module requirements, test bench validation before automotive installation

**[Risk] Network configuration complexity** → Mitigation: Provide ESPHome template with placeholder IP addresses, document network setup process

**[Risk] Loss of Wi-Fi fallback for configuration** → Mitigation: Configure serial console access via USB, document recovery procedures

**[Trade-off] Wired connection limits installation flexibility** → Accepted: POE infrastructure already planned, single cable simpler than power + Wi-Fi

**[Trade-off] Additional external components vs integrated Shelly** → Accepted: Isolation and reliability benefits outweigh complexity

## Migration Plan

### Phase 1: Hardware Preparation
1. Source ESP32-POE-ISO board (recommend -IND variant for temperature rating)
2. Source 3.3V compatible 2-channel optocoupled relay module meeting automotive specifications
3. Prepare automotive-grade Ethernet cable with appropriate length
4. Configure POE switch port and network addressing

### Phase 2: ESPHome Configuration
1. Adapt existing `transit-door-interface.yaml` for ESP32-POE-ISO board
2. Update GPIO pin assignments per new mapping
3. Replace Wi-Fi configuration with Ethernet settings
4. Test compilation and basic functionality on bench

### Phase 3: Installation
1. Power down existing Shelly system
2. Disconnect Shelly from Ford connector and power
3. Install ESP32-POE-ISO with new Ethernet connection
4. Connect relay module inline with lock control wires per wiring diagram
5. Test all door sensors and lock functions

### Phase 4: Integration Testing
1. Verify Home Assistant device discovery and functionality
2. Test all door state changes and logging
3. Test lock/unlock commands with 500ms pulse timing
4. Validate network connectivity and diagnostics

### Rollback Strategy
Keep original Shelly hardware and configuration as backup. In case of issues:
1. Power down ESP32-POE-ISO system
2. Reconnect original Shelly hardware
3. Restore house battery power connection
4. Re-enable Wi-Fi connectivity
5. Verify Home Assistant integration restoration

## Open Questions

**Network Security**: Should ESP32 be on isolated VLAN or main van network? Need to assess existing network architecture.

**Redundancy**: Is backup power source needed for critical door monitoring? Consider impact of POE switch failure scenarios.

**Expansion Planning**: Which additional sensors/features should be designed for in GPIO allocation? Engine monitoring, temperature sensors, etc.

**Environmental Testing**: What validation is needed for automotive temperature/vibration environment with new hardware?