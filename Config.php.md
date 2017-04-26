## Config.php Documentation

The Config class was created to easily extract the values from the config global variable. The values include information about the MySQL Database, the names of session and cookie variables, and other global values that may be used anywhere throughout the program.
***

public static function **********************get($path = null)**********************

The get() function accepts a path string like 'mysql/host' where it breaks down the path and finds what the value is within the ```````````$_GLOBAL['config']``````````` variable declared in the ```````````core/init.php``````````` class.

