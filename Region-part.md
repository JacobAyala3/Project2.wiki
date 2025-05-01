Purpose:
The Region component features a 2D vector<vector<char>> which uses characters to represent zone types ('R', 'I', 'C', '-', 'T', 'P') in each cell. The program reads data from CSV files that are split into individual lines which populate a 2D vector of characters that represent different zones in the city. The grid present in Region component serves as a basis for calculations of zone growth and pollution because it gets modified directly in order to reflect real-time modifications during simulation steps.
Data Structures:
The map is stored as vector<vector<char>> grid, representing each cell.
Zones: 'R' is residential, 'I' is industrial, 'C' is commercial, '-' is road, 'T' is powerline, '#' is powerline over road, 'P' is powerplant.
Pollution is calculated per zone type.

Functionality:

loadRegion(): Reads the CSV map.

displayRegion(): prints grid to console.

growResidential/Commercial/Industrial(): Adds new zones near old ones with slowdown.

calculateTotalPollution(): Totals pollution across the entire region.

calculatePollutionInArea(x1,y1,x2,y2): Computes pollution in a area.

