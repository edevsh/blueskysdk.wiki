## Installation

Please follow these steps for installation:

1. Add `"shahmal1yev/blueskysdk": "^1.4.2-beta"` to `composer.json`
2. Run `composer install` or `composer update`
 
## Instantiate

```php
<?php

use Atproto/Client;

$client = new Client();
```

## Authenticate

```php
<?php

$client->authenticate('handle', 'password');
```

## Make API Calls

```php
<?php

$me = $client->app()->bsky()->actor()->getProfile()->forge()
    ->actor($client->authenticated()->did())
    ->send();

echo $me->followersCount();
```