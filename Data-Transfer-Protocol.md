Data from the Arduino master is sent to the Raspberry Pi for processing. This data is transferred as a JSON-Formatted string that can easily be interpreted and modified. Currently, the JSON String contains data regarding:
 - CO2 Concentration
 - O2 Concentration
 - Temperature
 - Pressure

To access this data, use the built-in loads() function found in the Python standard JSON library. This will return a dictionary of values found in the string, whose values can be accessed as normal.