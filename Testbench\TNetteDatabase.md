Working with database (Nette\Database)
-----------
Testbench is taking care of database creation and deletion. It can also load SQLs. Now it's up to you. Get Context and do whatever you want to do:

```php
use \Testbench\TNetteDatabase;

public function testDatabase()
{
	$em = $this->getContext();
	//Tester\Assert::...
}
```

Pretty easy, right?

Database tests can be very expensive and long running. You can mark them as slow:

```php
use \Testbench\TCompiledContainer;
use \Testbench\TNetteDatabase;

public function testDatabaseSqls()
{
	$this->changeRunLevel(\Testbench::SLOW); //or $this->markTestAsVerySlow();
	//expensive test
}
```

It will skip this test if you run it with low runlevel (0 is default). You have to set `RUNLEVEL` environment variable to run this test: `$ RUNLEVEL=10 vendor/bin/run-tests ...`
