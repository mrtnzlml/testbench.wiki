Testbench prepares DIC for you so you can use it easily in your tests:

```php
use \Testbench\TCompiledContainer;
public function testWhatever()
{
	/** @var \Nette\DI\Container $serviceLocator */
	$serviceLocator = $this->getContainer();
	//use it...
}
```

It's of course possible to get service using `$this->getService('Nette\Application\Application');`