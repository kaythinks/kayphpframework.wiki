The Cron class has two  methods namely,

***
**`public function run()`**
This method is called when running the cron e.g **(new Cron())->run()**

The method accepts logics for running the cron e.g 

        **`public function run()`**

	**`{`**

		**`$this->logic(Testcron::class);`**

		**`//Add as many cron jobs as you like`**

	**`}`**
