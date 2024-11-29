## Installation

Please follow these steps for installation:

1. Add `"shahmal1yev/blueskysdk": "^1.4.2-beta"` to "require" object in `composer.json`
2. Run `composer install` or `composer update`
 
## Get Client

An instance of `Client` class will save you from various difficulties. ;)

```php
<?php

use Atproto/Client;

$client = new Client();
```

## Authenticate

If you want call to endpoints that requires authentication then get a token for your account.

```php
<?php

$client->authenticate('handle', 'password');
```

## Make API Calls

You can get any lexicon instance using `Client`. Before calling to `forge` method, replace dot notation in the NSID of the lexicon with method chaining, then apply it to the `Client` instance.

All parameters of lexicons are available on instantiated lexicons. You can manipulate them via using names which is defined on official documentation of BluSky.

To call endpoints requiring authentication, obtain a token for your account:

```php
<?php

$me = $client->app()->bsky()->actor()->getProfile()->forge()
    ->actor($client->authenticated()->did())
    ->send();

echo $me->followersCount();
```

**Note:** Each response returns with an instantiated custom response object. This means each item on the response object may have objects that implement casting. For example, if response has a 'createdAt' item then it will must return as `Carbon` object when you call it:

```php
use Carbon\Carbon;

/** @var Carbon $createdAt */
$createdAt = $me->createdAt();
```