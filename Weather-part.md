Purpose

Introduces environmental events to make the simulation dynamic. Adds realism and random obstacles to growth.

Data Storage

Uses an enum WeatherEvent { NONE, TORNADO, HEATWAVE }

Functionality

getRandomWeather(int timeStep): creates an event every 5 steps.

weatherToString(): Converts enums to string.

Tornado: Destroys a random cell for damages.

Heatwave: Slows growth for that step.