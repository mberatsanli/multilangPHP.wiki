## > GET function
```php 
multilang::get($req, $return);
```

| $return | what is does |
|--|--|
| 1 | return |
|--|--|
| 0 | echo |
|--|--|


| $request | what is does | output example |
|--|--|--|
| lang | Gives you the language selected by the user | en |
| dir | Gives you the directory | ../demo/langs/ |
| log | Gives the log of the library | array() |
| log_last | Gives the last log the library | The current language is set tr |
| dir&lang | Gives the language file directory selected by the user | ../demo/langs/tr.php |