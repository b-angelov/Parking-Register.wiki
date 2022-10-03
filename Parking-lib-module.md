#### Parking lib module consists of three classes, two of which are required to run the project, the rest implement some in-console preview options, as well as some test environment functions.

## Checking class

 * ### Method messages (dict)

   Messages method implements labels used in the class member methods as key-value pairs, where the key is in English and display value of the messages defaults to Bulgarian. Other languages translation is currently unavailable.

 * ### Method time_modes (dict)

   Time modes defines conversion mechanisms for general time units (hours, days, weeks, months, years) to hours (as key-lambda function pairs), which is the mechanism used in the class.
   Note, that a month is considered exactly 30 days, for equal pricing measurement thus, longer periods may sometimes not be exactly a calendar month due to month length differences. Same applies to years, where no leap year is considered.

  * ### Method price_list (dict)

    Defines pairs between time unit (hour, day, week, month, year) and price for the unit. This is used in price calculation later. See calculate price method.

  * ### Method__init__ (function)

    #### Checking class accepts two parameters: time_mode and dbname
     
    * ##### time_mode (str) : 
      Sets default time unit for the accepted units. Function names are those, accepted by the time_modes method. time_mode instance variable is initialized upon call. Defaults to **"hours"**

     * ##### dbname: 
       Sqlite3 database file name. Can be any name for database, accepted by sqlite3 module, as well as ":memory:" , which will load the database in memory. Defaults to **"parking.db"**

     #### Instance methods, initialized on initialization are:

      * ##### db (str):
        The database defined with dbname.

      * ##### bases (Database object):

        Database class instance.

      * ##### units_till_next

        Defines count of time units, until next time unit is considered in pricing. See price_till_next_method.

