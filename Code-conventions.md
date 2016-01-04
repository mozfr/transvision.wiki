Our minimum requirement for PHP is PHP 5.6, our production server runs Debian 8.

Generally speaking we try to follow the [PSR standards](https://github.com/php-fig/fig-standards/tree/master/accepted).

A few key points to take into account:
* Indentation is 4 spaces, never use tabs;
* Remove spaces at end of lines or blank lines;
* Variable names use underscore notation $locale_code;
* Use meaningful variable names;
* All classes must be namespaced;
* Method and function names use camelCase: getLanguage();
* Add a single space after each comma delimiter;
* Add a single space around operators (==, &&, ...);
* Add a comma after each array item in a multi-line array, even after the last one;
* Add a blank line before return statements, unless the return is alone inside a statement-group (like an if statement);
* Use braces to indicate control structure body regardless of the number of statements it contains;
