# Create a Plug-in for Proteus
To create a plug-in for Proteus you must implement the [SplObserver interface of PHP](https://secure.php.net/manual/en/class.splobserver.php) and understand the mechanism behind it.

## Implementing the interface
There is only one method that you need to implement, it is called `update`