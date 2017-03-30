# Introduction
PHPSerial requires the PHP extension Digital I/O to communicate with the serial ports. Direct I/O can be downloaded from [here](https://pecl.php.net/package/dio).

# Setting up your project
Download the SerialPort.php file and place it somewhere in your project folder.
To use the SerialPort class in your project include it in the following way:
```php
require('SerialPort.php');
```
Now let's create a new instance of the class for the COM1 port.
```php
$port = new SerialPort("COM1", 9600);
```
We can open the port using the open function.
```php
$port->open();
```