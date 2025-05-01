Purpose:
The Simulation component handles the simulation timeline by calling growth and weather functions step by step. As a component the Simulation controls the loop flow while it directs both the Region and Weather components without maintaining internal data structures. Temporary flags (such as slowedGrowth) impact program behavior according to weather conditions through the simulation while the program prints data at predefined times.

Data Storage

Uses an enum WeatherEvent { NONE, TORNADO, HEATWAVE }

Functionality

getRandomWeather(int timeStep): creates an event every 5 steps.

weatherToString(): Converts enums to string.

Tornado: Destroys a random cell for damages.

Heatwave: Slows growth for that step.