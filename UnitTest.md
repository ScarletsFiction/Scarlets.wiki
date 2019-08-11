Using Unit Test is pretty simple, all you need is just add a PHP file inside `/tests` folder.<br>

![unit_test](https://user-images.githubusercontent.com/11073373/62832318-77862480-bc56-11e9-8484-dfec81f77b5d.png)

### Note
In this folder you can add as many file as you want for testing.<br>
But you shouldn't declare any `function/class/variable` outside of function scope if you don't want any conflict with other test file.<br>

## Running tests
Every test file will be tested after calling this command line.<br>

```sh
$ scarlets test
```

## Create new test file
The test file must be a PHP file and it can contain more than one test case.<br>
Before you're doing any test it's better to describe it first what it going to be tested.<br>

```php
$describe("Your tests file description or title");
```

And after that you can create new scope of function as a sandbox of your code.<br>

```php
$it("Testing something", function($assert){
  $result = 3 * 2;

  // Make sure it return 6
  $assert::equal($result, 6);
});
```

If there are no error and incorrect result, it would return *Success* on the CLI.<br>
But on different case, below will return *Failed* and the execution will be returned.<br>

```php
$it("Testing something", function($assert){
  $result = 3 + 2;

  // Make sure it return 6
  $assert::equal($result, 6);

  // The execution won't reach here
  // ...
});
```

### Notes
This documentation still haven't finished yet because some feature still being developed.