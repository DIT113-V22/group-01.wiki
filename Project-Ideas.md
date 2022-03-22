## Questions
- What you are going to make?
- Why will you make it?
  - What problem does it solve?
- How you are going to make it?
  - What kind of technology you are going to use?

## Focus
The car should be an (essential) *detail* that makes the prototype of your business case more illustrative, **not** the focus of your prototype. If you start thinking like that then you will see that you can be very creative in what you can do.

## Technology
- App: Android & Java
- Car: Arduino & C++

## Brainstorming project ideas
These are the ideas from the brainstorming grouped together into potential projects. The features listed are just ideas, and not concrete plans since the complexity of the features first has to be estimated. Autonomous and manual mode would be part of all these project ideas.

- Path finding
  - Guide, could help students find a room
  - Multiple stations with relative positions
  - Target would be 2m radius around the station, to allow for inaccuracy
  - ❌ Not possible since the car can't know its location
- Robo wars
  - Crushers, name of our prev project, fits great
  - A bit opposite of obstacle avoidance (Switch to hunting obstacles)
  - Would need to work out rules and how to win
  - Cars just bumping into each other doesn't sound to spectacular
  - ⚠ Comes best to live with multiple cars, thus we would need to team up with other teams
- Line follower `(main ideas from the brainstorming)`
  - Could work in warehouses were the lines represent tracks
  - Automatically adapt speed to the car in front
  - Parallel parking (for at the pickup station)
  - Overtaking cars / intersections
  - Emergency break voice commands which stops all cars
  - ❌ The car doesn't have the right sensors / config for following lines
  - ❓ Would maybe work without lines and just a track made of walls?
- Exploration car
  - Uses the sensors to draw a 2D map of the room and the obstacles in it
  - Detects where the obstacles and walls are
  - ⚠ Probably needs to know the cars location to some degree, don't expect much
- Maze solving car
  - Uses the sensors to follow the walls and get through a maze
  - Would need to detect when the car arrived at the finish
  - ⚠ Hard to combine with other ideas so far
- Racing
  - Time trial
  - Drive manually against autonomous car
  - Race each other
  - Emulator mod for the race track
- Drivers License Training App
  - ✅ Got great feedback
  - tbd

## Brainstorming feature ideas
- Stay violent
  - Crushers
  - RoboWars
  - Collisions
    - From obstacle avoiding to hunting others
  - Add a gun to the system
- Banking system
  - Cash truck
  - ATM on need
- Autonomous Driving
  - Obstacle avoidance
- Driving
  - Manual Driving
    - Adapted cruse control
    - **Line tracker**
      - Line as road so to say
      - Warehouse context
  - Autonomous Driving
  - Emergency brake for both modes (obstacle avoidance)
- Following (other car, person, etc)
  - Keep same distance
  - Automatically adapt speed
- Parking
  - Parallel parking
- Voice commands
  - Emergency brake for both modes (obstacle avoidance)
- Time trial game
  - Race
  - Avoid obstacles
- Overtaking
- Maze-solving car
- Mini-map drawing car
  - Uses sensor to draw where obstacles / walls are located