Working with database (Doctrine)
-----------
Testbench is taking care of database creation and deletion. It can also load SQLs. Now it's up to you. Get entity manager and do whatever you want to do:
```php
use \Testbench\TDoctrine;
public function testDatabase()
{
	$em = $this->getEntityManager();
	//Tester\Assert::...
}
```
Pretty easy, right?
