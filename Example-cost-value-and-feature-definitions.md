# Crushers' Crash Course

**Here to make you, crush the test!**

## Stakeholders

- Developers
- Customer
  - Drivers license teacher
  - Drivers license student
  - Driver

## Features

### 1. Controll the cars remotely via an api `(crucial)`

As a developer,
I want to controll the cars remotely via an api,
In order to reduce the scope of work when adding new car features to the app.

**Requirements:**

- [ ] The data from the following car sensors can be read via the api:
  - [ ] Odometer
  - [ ] Heading sensor
  - [ ] Infrared sensor
  - [ ] Ultrasound sensor
  - [ ] Camera
- [ ] The following car data can be read via the api:
  - [ ] Status: (Disconnected - when the car doesn't respond, Working, Broken)
  - [ ] Distance traveled
  - [ ] Current speed
- [ ] The car can perform the following actions:
  - [ ] Change speed (using percentage)
  - [ ] Change direction (forward/backward)
  - [ ] Turn left/right (using angle)
  - [ ] Emergency stop ALL cars
  - [ ] Blink
- [ ] This api should use the MQTT protocol
- [ ] A java sdk is created for this api
- [ ] The api implementation and sdk are fully tested

**Tasks:**

- [ ] Define the MQTT topics
- [ ] Setup MQTT on the car
- [ ] Setup MQTT for the sdk
- [ ] Implement the sensor topics on the car
- [ ] Implement the commands on the car
- [ ] Implement the sdk calls
- [ ] Test the api implementation on the car
- [ ] Test the sdk

### 2. Connect cars to the app `(crucial)`

As a customer,
I want to connect cars to the app,
In order to allow the app to visually demonstrate scenarios.

**Requirements:**
tbd

**Tasks:**
tbd

### 3. Answer a drivers license question `(high value / low cost)`

tbd

### 4. Choose a set of questions to quiz `(high value / low cost)`

tbd

### 5. See illustrations showing the scenarions described in the questions `(high value / high cost)`

tbd

---

**List from meeting notes:**

- Theory
  - Split into Practice questions and other to take exam
  - illustrations and visual scenarios for the practice questions: car shows the question
  - choice of loading question into emulator -> see what is actually happening
  - if we pick one of the answers it shows the solution in real time (emulator time)
  - voice commands for a, b, c, d, e -> with button
  - (if possible) Convert google map of Gothenburg to GMCE map 🔥
  - load city maps based on user input
  - share score/progress with others (social media platforms?)
  - road map with topics, selecting one or more based on preference
- DRIVING
  - shares the loading in feature of maps
  - manual controls for user
  - tilting for steering would be cool
  - camera modes (top down vs first person) -> static dashboard in 1st person?
  - blinkers
  - Virtual cars that obey traffic laws
  - Chaos mode: opposite of obeying laws
