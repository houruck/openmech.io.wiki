### A mech is a sum of its parts and should be highly customisable.

The following document is the specification of the mech data model.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [BCP 14](https://tools.ietf.org/html/bcp14) [RFC2119](https://www.ietf.org/rfc/rfc2119.txt) [RFC8174](https://tools.ietf.org/html/rfc8174) when, and only when, they appear in all capitals, as shown here.

## Table of contents:

1. [Data domain](#1-data-domain)
2. [Entities](#2-entities)
3. [Relations](#3-relations)
4. [Example](#4-example)

# 1. Data domain:

| Name| Logical Type | Other information |
| --- | --- | --- |
| id | INT | Size: # |
| product | VARCHAR | Size: # |
| type | VARCHAR  | Size: # |
| name | VARCHAR | Size: # |

The primary key MUST be unique and it SHOULD be a surrogate key. Natural keys can change.

# 2. Entities:

* 2.1 Frames
* 2.2 Hardware
* 2.3 Resources
* 2.4 Software
* 2.5 Weapons

## 2.1 Frames:

**Types:**
+ A - light
+ B - medium
+ C - heavy

Light frames are the mechanical skeletons for power armours and other 
This frame category is ideal for reconnaissance roles.
Medium frames are all-rounders.
Heavy frames are the foundations for lumbering giants.

## 2.2 Hardware:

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

**Attributes:**

| Name | Data Type | Other information |
| --- | --- | --- |
| id | 	Domain: id | The primary unique id of the hardware instance, serial number |
| hw_id | Domain: product | The primary unique id of the hardware, product number |
| type | Domain: type | The type of the hardware |
| name | Domain: name | The name of the hardware |

## 2.3 Resources:

Hardware can generate or use resources.

**Types:**

+ Hitpoints
+ Fuel
+ Hydraulics
+ Electricity
+ Heat
+ Ammo

## 2.4 Software:

Software is a key compontent in Electronic Warfare (EW) and Cyber Warfare (CW).
Software has minimal hardware requirement.
Overheated hardware can cause software errors.

**Types:**

+ Operating System
+ Firmware
+ Driver

## 2.5 Weapons:

Weapons can be mounted on hardpoints or used with manipulators. Weapons can have attachments. Weapons usually generate heat and consume ammo.

# 4. Example:

Below is a representation of a light mech in JSON format. // WIP

```json
{
  "id": "HWK4522306",
  "name": "my little mecha",
  "frame": {
    "id": "O8NL20KLKJ",
    "hw_id": "1",
    "type": "a",
    "name": "generic light frame",
    "hardware": [
      {
        "id": "GI3BVIZFYK",
        "hw_id": "5",
        "type": "head",
        "name": "generic light head",
        "software": [
          {
            "id": "12cn18tty2",
            "sw_id": "4",
            "type": "firmware",
            "name": "generic light head firmware"
          },
          {
            "id": "l6kaekd1uh",
            "sw_id": "5",
            "type": "driver",
            "name": "advanced sensor suite"
          }
        ]
      },
      {
        "id": "EUJDFZS8VZ",
        "hw_id": "4",
        "type": "chassis",
        "name": "generic light chassis",
        "software": [
          {
            "id": "l6kaekd1uh",
            "sw_id": "3",
            "type": "operating system",
            "name": "Mech OS 3.15"
          }
        ]
      },
      {
        "id": "ZJN89B7KQH",
        "hw_id": "2",
        "type": "manipulator",
        "name": "generic light arm",
        "software": [
          {
            "id": "zfxp9rugve",
            "sw_id": "1",
            "type": "firmware",
            "name": "generic light arm firmware"
          }
        ]
      },
      {
        "id": "SN0JNUSGE3",
        "hw_id": "2",
        "type": "manipulator",
        "name": "generic light arm",
        "software": [
          {
            "id": "0vxs8w1v1z",
            "sw_id": "1",
            "type": "firmware",
            "name": "generic light arm firmware"
          }
        ]
      },
      {
        "id": "8BEE23I7OI",
        "hw_id": "3",
        "type": "locomotion",
        "name": "generic light leg",
        "software": [
          {
            "id": "b9ah0wnbes",
            "sw_id": "2",
            "type": "firmware",
            "name": "generic light leg firmware"
          }
        ]
      },
      {
        "id": "NSPDXS0ZJB",
        "hw_id": "3",
        "type": "locomotion",
        "name": "generic light leg",
        "software": [
          {
            "id": "jso0tcqpow",
            "sw_id": "2",
            "type": "firmware",
            "name": "generic light leg firmware"
          }
        ]
      }
    ]
  }
}
```