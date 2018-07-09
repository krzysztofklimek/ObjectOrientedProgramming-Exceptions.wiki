Data class (in prData package) has one real number sequence array, one array of
string keeping building data errors and minimum and maximum values to be used for
some calculations.

* **public Data(String[], double, double)**
It extracts data to be used from the array of string given in the first parameter.
double numbers will be stored in the array of double named data and no
double values will be stored in the array of String named errors. Second
and third parameters give us the minimum and maximum values (min and max)
to be used for some calculations.

* **public double averageCalculation()**
It will return the average of the values stored in data which are greater or equal
than min and lower or equal than max. A DataException will be thrown
when there is no data in the range.

* **public double standardDeviationCalculation()**
It will return the standard deviation of the values stored in data which are
greater or equal than min and lower or equal than max. It will forward the
DataException thrown by averageCalculation when there is no data in
the range.

* **public void setRange(String minmax)**
It will update min and max values from the string parameter when values are
separated by semi-colon. A DataException will be thrown on any error (no
enough values, parsing error, etc).
