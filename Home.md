Welcome to the MyGenFunctions-cpp wiki!

~~~ c++
 
 //////////////////////////////////////////////////////////////////////////////////////////////////////////////////
 //----------------------------------------- General Functions ---------------------------------------------------
 //////////////////////////////////////////////////////////////////////////////////////////////////////////////////
  
 /*-------------------------------------------------

	Load files
	Handle load file exception.
	Load data into a string vector
	utilizing end-of-line as a separator,
	and returns vector.

	Requirement:
		#include <string>
		#include <fstream>


  --------------------------------------------------*/
vector<string> loadFile(string filePath);

/*-------------------------------------------------

   Rounds a double to a wanted decimal place.

   Requirement:
		#include <cmath>

 --------------------------------------------------*/
double roundToDecimal(double num, unsigned numDecimal);

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////
//----------------------------------------- Console Functions ---------------------------------------------------
//////////////////////////////////////////////////////////////////////////////////////////////////////////////////

/*-------------------------------------------------

   When converting a double to string
   and then displayed.
   c++ will display all the double decimals.

   doubleToStringDecimal() will round the double
   to the wanted decimal place,

   Requirement:
		#include <iostream>	
		#include <string>
		#include <sstream>
		RoundToDecimal()

 --------------------------------------------------*/
string doubleToStringDecimal(double num, unsigned numDecimal);

/*-------------------------------------------------

	Accepts and validates the user input
	if it is an integer.
	Takes a string as an argument
	(question to be displayed),
	and returns the validated integer input.

	Requirement:	
		#include <iostream>		
		#include <cmath>
		#include <string>

 --------------------------------------------------*/
int intCheckInput(string question);

/*----------------------------------------------------

	Clears the console screen.
	
	Requirement:
		#include <iostream>

 ----------------------------------------------------*/
void clearScreen(unsigned numLinesToClear);

/*----------------------------------------------------

	Waits for a key to be pressed.

	Requirement:	
		#include <iostream>		
		#include <conio.h>      
		clearScreen()

 ----------------------------------------------------*/
void pressKeyToContinue(unsigned numLinesToClear);

/*----------------------------------------------------

	Displays banner

	Requirement:
		#include <iostream>
		#include <string>

 ----------------------------------------------------*/
void displayBanner(string title);

/*----------------------------------------------------

	Displays a table of data string in the console

	Requirement:
		#include <iostream>		
		#include <string>

 ----------------------------------------------------*/
void displayTable(string tableName, vector<string> &colNames, vector<vector<string>> &dataRows);

/*------------------------------------------------------

	Sets size of the Console's window
	and position the console in desktop screen
	utilizing the variable positionConsole

	position_console values:
		"center", "leftCenter", "rightCenter",
		"topLeft", "topCenter", "topRight",
		"bottomLeft", "bottomCenter", "bottomRight".

	Requirement:
		#include <iostream>
		#include <string>
		#include <windows.h>

 --------------------------------------------------------*/
void consoleSize(int consoleWidth, int consoleHeight, string positionConsole);

~~~
