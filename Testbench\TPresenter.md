Testing restricted areas
-----------
```php
use \Testbench\TPresenter;
public function setUp()
{
	$this->logIn();
	// OR:
	$this->logIn(1); //with user ID
	$this->logIn(1, 'role'); //with user ID and role
	$this->logIn(1, ['role1', 'role2']); //with user ID and roles
	$this->logIn(1, ['role1', 'role2'], ['data']); //with user ID and roles and additional data
}
```

You can use logout as well:
```php
use \Testbench\TPresenter;
public function tearDown()
{
	$this->logOut();
}
```

Testing signals
-----------
```php
use \Testbench\TPresenter;
public function testSignal()
{
	$this->checkSignal('action-name', 'signal-name');
}
```


Testing forms
-----------
```php
use \Testbench\TPresenter;
public function testSearchForm()
{
	$this->checkForm('action-name', 'form-name', [
		'input' => 'value',
	]);
}
```

It's just simple stupid test. Testbench is going to help you only with basic and boring tasks. You are the tester so you can do whatever you want after this test:
```php
use \Testbench\TPresenter;
public function testSearchForm()
{
	$response = $this->checkForm('action-name', 'form-name', [
		'input' => 'value',
	]);

	//Tester\Assert::... with $response
}
```

Testing redirects
-----------
```php
use \Testbench\TPresenter;
public function testRedirect()
{
	$this->checkRedirect('action-name');
	$this->checkRedirect('action-name', '/presenter/action'); //optional destination URL
}
```

Testing exceptions
-----------
Yes, this is just pure Nette\Tester. But stay tuned... :)
```php
use \Testbench\TPresenter;
public function testRenderException()
{
	Tester\Assert::exception(function () {
		$this->checkAction('exception');
	}, 'Latte\CompileException');
}
```

Testing JSON output
-----------
Still in progress. It would be nice if you could check output using match method from Nette\Tester. But for now:
```php
use \Testbench\TPresenter;
public function testJsonOutput()
{
	$this->checkJson('json-action');
}
```

Testing RSS and Sitemaps
-----------
```php
use \Testbench\TPresenter;
public function testRss()
{
	$this->checkRss('rss');
}

public function testSitemap()
{
	$this->checkSitemap('sitemap');
}
```

This test expects minimal template for RSS:
```latte
{contentType application/xml; charset=utf-8}
<<?php ?>?xml version="1.0" encoding="UTF-8"?>

<rss version="2.0">
	<channel>
		<title>TITLE</title>
		<link>{link //:Presenter:default}</link>

		<item n:foreach="$posts as $post">
			<title>{$post->title}</title>
			<description>{$post->content}</description>
		</item>
	</channel>
</rss>
```

And Sitemap:
```latte
{contentType application/xml; charset=utf-8}
<<?php ?>?xml version="1.0" encoding="UTF-8"?>

<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
	<url n:foreach="$sitemap as $s">
		<loc>{link //Homepage:default}</loc>
	</url>
</urlset>
```