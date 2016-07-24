Nette Tester uses by default PHP **without** INI configuration files. If you have problem with for example PHP tokenizer extension, you should add it to the `php-win.ini` or `php-unix.ini` (depends on OS) to the `tests` folder. Your INI config can look like this:

```ini
extension=tokenizer.so
extension=simplexml.so
extension=xml.so
extension=dom.so
```

Remember, this is example from Ubuntu 16.04. It can be different for you. On Windows you should probably use different extensions ending with `.dll`.

Maybe better solution is to use `-C` switch like this: `vendor/bin/run-tests tests/ -C`. In this case you don't have to use custom INI files, because system PHP INI is taken into account.