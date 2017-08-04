# A mech is a sum of its parts and should be highly customisable.

The following document is the specification of the mech resource model.

+ Mech
+ Frame
+ Parts
+ Resources
+ Weapons

**Example:**

A mech is a sum of its parts and should be highly customisable.

```json
{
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
```