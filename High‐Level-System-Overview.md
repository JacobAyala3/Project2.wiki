![M](https://github.com/user-attachments/assets/1e726ad2-8dd3-4391-a0b1-2a7d23fef583)

Major Components

main.cpp: Manages input, file loading, and controls the simulation loop.

region.cpp / region.h: Manages the map, loading map, printing, growth, and pollution.

simulation.cpp / simulation.h: Runs the time-step simulation, triggers weather events.

weather.cpp / weather.h: Provides random weather occurrences (tornados and heatwaves).

Data Structures:
2D vector<vector<char>> used to represent the city map.