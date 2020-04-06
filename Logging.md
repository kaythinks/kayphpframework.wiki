Logging  is quite important in any framework, this framework has a Logger class with two methods for logging namely,
***
**`public static function message(string $input) : null `**

This method is for logging information e.g **Logger::message('Data is present')**


***
**`public static function error(\Exception $e)`**

This method is for logging errors by passing the exception object as an argument e.g **Logger::error($e)**. This method gives a very detailed information about the error type.

***
