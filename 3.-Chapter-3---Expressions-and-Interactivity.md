### The `cin` Object
- Standard input object
- Requires iostream file as the cout statement does
- Used to read information from keyboard
- Information retrieved from cin with >>
- Input from cin is stored in variables
- Converts data to the type that matches the variable
- A prompt statement (cout<<) is required to instruct the user to enter data for each cin statement.
- Can be used to input more than one value (ie cin >> height >> width;)
  - Multiple values from keyboard must be separated by spaces
  - Order is important, first value entered goes to first variable entered

### 3.7 Formatting Output
- Can control how output displays for numeric, string data:
  - Size
  - Position
  - Number of digits
- Requires iomanip header file
- Stream manipulators
  - Used to control how an output field is displayed
  - Some affect just the next value displayed
    - setw(x): print in a field at least x spaces wide. Use more spaces if field is not wide enough
  - Some affect values until changed again:
    - Fixed: use decimal notation for floating-point values
    - setprecision(x): when used with fixed, print floating point value using x digits after the decimal. Without  fixed, print floating-point decimal value using x significant digits
    - Showpoint: always print decimal for floating point values



