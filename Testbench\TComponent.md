Testing UI\Control render
-----------
See: https://tester.nette.org/#toc-assert-match
```php
use \Testbench\TComponent;
public function testComponentRender()
{
	$control = new \Component;
	$this->checkRenderOutput($control, '<strong>OK%A%'); //match string
	$this->checkRenderOutput($control, __DIR__ . '/Component.expected'); //match file content
}
```
