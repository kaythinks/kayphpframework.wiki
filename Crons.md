
***
The Cron class has two  methods namely,

***
**`public function run() : void`**

This method is called when running the cron e.g **(new Cron())->run()**

The method accepts logics for running the cron e.g 

       public function run()
	{
	    $this->logic(Testcron::class);
	    //Add as many cron jobs as you like
	}


	

***
**`public function logic(string $className) : void`**

This method is used for instantiating the class with the logic e.g **$this->logic(Testcron::class)**