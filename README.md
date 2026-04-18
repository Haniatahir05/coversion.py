## Data Conversion Utility
A lightweight Python application designed to handle various data transformation tasks. This utility provides a streamlined way to convert between different units, formats, or data types with high precision and minimal user effort.
## Core Features
* Unit Conversion: Supports a wide range of conversions (e.g., Temperature, Length, Weight, or Volume).
* Data Type Transformation: Efficiently handles conversions between string, integer, float, and boolean formats.
* Precision Handling: Ensures accuracy in mathematical transformations using Python's robust numerical libraries.
* Interactive CLI: A simple command-line interface that guides the user through the conversion process.
## Technical Implementation
The application is built using standard Python practices to ensure speed and readability:
* Modular Logic: Functions are used to isolate specific conversion formulas, making the code easy to maintain.
* Input Sanitization: Includes basic checks to ensure user inputs are valid numerical values before processing.
* Control Flow: Utilizes a menu-driven approach with if-elif blocks to navigate different conversion categories.
* Mathematical Accuracy: Implements standard formulas
  (e.g., $Celsius = (Fahrenheit - 32) \times \frac{5}{9}$) for reliable results.
  ## Installation & Usage
  ### Prerequisites
  * Python 3.x installed. Check your version with:
   ```Bash```
   python --version
   ```Bash```
### Running the Script
  1. Clone the repository:
   ```Bash```
  git clone https://github.com/Haniatahir05/coversion.py.git
   ```Bash```
 2. Navigate to the project folder:
   ```Bash```
   cd coversion.py
   ```Bash```
 3. Execute the utility:
    ```Bash```
    python conversion.py
    ```Bash```
## Sample Workflow
1. Choose Category: Select the type of conversion you need (e.g., Currency, Length, or Data format).
2. Input Value: Enter the numerical value you wish to convert.
3. View Result: The script calculates and displays the converted value instantly.
4. Repeat/Exit: Choose to perform another conversion or close the program.
## Future Enhancements
* Adding support for real-time currency conversion using an external API.
* Implementing a Graphical User Interface (GUI) using PyQt6.
* Adding batch conversion support for processing lists of values from a CSV file.
