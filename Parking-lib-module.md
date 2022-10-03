#### Parking lib module consists of three classes, two of which are required to run the project, the rest implement some in-console preview options, as well as some test environment functions.

## Checking

 * ### Method messages (dict)

   Messages method implements labels used in the class member methods as key-value pairs, where the key is in English and display value of the messages defaults to Bulgarian. Other languages translation is currently unavailable.

 * ## Method time_modes (dict)

   Time modes defines conversion mechanisms for general time units (hours, days, weeks, months, years) to hours, which is the mechanism used in the class.
   Note, that a month is considered exactly 30 days, for equal pricing measurement thus, longer periods may sometimes not be exactly a calendar month due to month length differences. Same applies to years, where no leap year is considered.
