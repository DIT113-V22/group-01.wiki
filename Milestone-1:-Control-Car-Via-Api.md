As a developer,
I want to control the cars remotely via an api,
in order to reduce the scope of work when adding new car features to the app.

[Link to Milestone](https://github.com/DIT113-V22/group-01/milestone/1)

### Requirements

- The system shall provide all the sensor data:
  - odometer
  - gyroscope
  - infrared
  - ultrasonic
  - camera

- The system shall calculate the following data:
  - distance traveled
  - current speed

- The system shall allow the motors to propel the car in any given direction
  - linearly
  - turning

- The system shall allow the user change the speed given percentage factor 
- The system shall provide a blinker for indicating direction of travel
- The system shall provide an emergency stop feature
- The api should use the MQTT protocol
- The api implementation is fully tested
- The system shall have an sdk (Facade) implemented to abstract MQTT commnads
- The sdk (Facade) is fully tested
