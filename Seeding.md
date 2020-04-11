This class has two methods namely,

***

**public function run()**

This method is used for seeding data into the database, it can be accessed like this,

               public function run()
	       {
	         $this->seedData('Countries', (new Request())->push([
			"country_name" => "Nigeria",
			"country_code" => "NG"
		 ]));

		$this->seedData('Countries', (new Request())->push([
			"country_name" => "USA",
			"country_code" => "US"
		]));

		$this->seedData('Countries', (new Request())->push([
			"country_name" => "Brazil",
			"country_code" => "BR"
		]));

		$this->seedData('Countries', (new Request())->push([
			"country_name" => "Qatar",
			"country_code" => "QR"
		]));

		//Close the Database connection
		$this->db->closeConnection();	
	}

Run this composer command **composer seed tables** to migrate the data into the database.

***

**public function seedData(string $model, $request)**

This method is used for seeding the Data. It is called in the **run** method like this **$this->seedData(string $model, $request)**. The $model variable must be the name of the Model declared in the Models folder.

***
