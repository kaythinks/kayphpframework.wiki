The Model class has a couple of methods namely ,
***
**`public function getDBType(array $data, string $key) : string`**

This method has a public access modifier hence it can only be accessed by instantiating the Model class.
It is used for declaring column types when migrating a table.

***
**`public static function create($request) : string`**

This method is used for creating data in the database by passing the request object as an argument e.g **User::create($request)**.

***
**`public static function createAuth($request) : bool`**

This method is used for creating data in the database by passing the request object as an argument e.g **User::createAuth($request)**.

***
**`public static function all() : array `**

This method is for retrieving all the table data from the database e.g **User::all()**

***
