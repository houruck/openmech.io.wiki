### A mech is a sum of its parts and should be highly customisable.

The following document is the specification of the mech data model.

+ Mechs
+ Frames
+ Hardware
+ Resources
+ Software
+ Weapons

## Hardware:

The parts that make up a mech.
Chassis is where the cockpit is usually located.
Head is optional, it usually hosts a sensor suite.
Manipulators are designed to hold weapons or other materials.
Locomotion components are responsible for movement.
Hardpoints are connections or mounting points. The engine is a key component acting as a power source.
Hardware has mass.
Software can be installed on hardware.

**Types:**

+ Chassis
+ Head
+ Manipulator
+ Locomotion

**Entity:**

| Name| Logical Type | Description | Other information |
| --- | --- | --- | --- |
| id | VARCHAR | The unique id of the hardware | Size: # |
| type | VARCHAR  | The type of the hardware | Size: 1 |
| name | VARCHAR | The name of the hardware | Size: # |

## Resources:

Hardware can generate or use resources.

**Types:**

+ Hitpoints
+ Fuel
+ Hydraulics
+ Electricity
+ Heat
+ Ammo

## Software:

Software is a key compontent in Electronic Warfare (EW) and Cyber Warfare (CW).
Software has minimal hardware requirement.
Overheated hardware can cause software errors.

**Types:**

+ Operating System
+ Firmware
+ Driver

## Example:

Below is a representation of a light mech in JSON format. // WIP

```json
{
  "mech": {
    "id": "1",
    "name": "my little mecha",
    "frame": {
      "id": "1",
      "type": "a",
      "name": "light frame",
      "hardware": [
        {
          "id": "2",
          "type": "manipulator",
          "name": "light arm",
          "software": [
            {
              "id": "1",
              "type": "firmware",
              "name": "light arm firmware"
            }
          ]
        },
        {
          "id": "2",
          "type": "manipulator",
          "name": "light arm",
          "software": [
            {
              "id": "1",
              "type": "firmware",
              "name": "light arm firmware"
            }
          ]
        }
      ]
    }
  }
}
```