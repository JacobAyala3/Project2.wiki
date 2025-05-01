Purpose:
The Weather component operates through the WeatherEvent enum class that defines three weather conditions as NONE, TORNADO, and HEATWAVE. The system employs time-based seeding of random number generation for the selection of weather events at periodic simulation steps. The system stores no permanent information since it creates decisions and settles each situation during individual time intervals.

Functionality:
Reads configuration from file

Calls runSimulation() in order to get the simulation started

Handles output every N refresh 

Prints weather events and tells the user where the slowing of growth happens

Prints final region and pollution tally at the end