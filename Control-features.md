# Enclosure power
Power state of the integrated power outlets

## States
- on (INITIAL)
- off

## Manual control
- Turn on power
- Turn off power

## Automatic control
(Depends on control mode)

### Auto off
Turn the power off x seconds after the printer turned off

### Copycat
Do nothing

# LED lighting (with automatic timeout)
Integrated LED lighting

## States
- on
- off (INITIAL)

## Manual
- Turn on
- Turn off

## Automatic
- Turn off after x seconds (resets with user interaction)

# Enclosure ventilation
Integrated ventilation for the print chamber

## States
- on
- off (INITIAL)

## Manual
nothing

## Automatic

### Turn on
Detect if the printer is running (by observing the extruder fan) and turn on accordingly

### Turn off
(Depends on control mode)

### Auto off
Turn the ventilation off x seconds after the printer turned off

### Copycat
Turn the ventilation off y seconds after the printer turned off

# External ventilation
External ventilation which is requiered to run if the enclosure ventilation is running

## States
- on
- on (external)
- off

## Manual
Hardware Switch (external): Turn on/off continuous operation

## Automatic
- Sync external ventilation with internal ventilation (only if the external switch is turned off).
- If the external switch is turned on, "turn off" the external ventilation.

# Heating
Heating for the enclosure

## Manual
- Set desired temperature
- Turn off

## Automatic
- Turn Heating on/off to reach desired temperature
