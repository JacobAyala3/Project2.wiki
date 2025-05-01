Purpose:
The Region component manages the city map framework which involves loading data from CSV together with growth logic applications and pollution computation.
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

