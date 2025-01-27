# Quick Start

## Installation

You can install the package with composer:

```bash
composer require shahmal1yev/blueskysdk:"^1@beta"
```

## Authentication

Authenticate to BlueSky easily with your credentials.

```php
use Atproto\Client;

$client = new Client();
$client->authenticate(getenv('BLUESKY_IDENTIFIER'), getenv('BLUESKY_PASSWORD'));
```

### Save and Restore Sessions

Export the session for later use:

```php
$saveToDatabase(json_encode($client->authenticated()));
```

Restore it when needed:

```php
use Atproto\Responses\Com\Atproto\Server\CreateSessionResponse;

$savedSession = new CreateSessionResponse(json_decode($savedSessionJSON, true));

$client = new Client();
$client->authenticate(getenv('BLUESKY_IDENTIFIER'), getenv('BLUESKY_PASSWORD'), $savedSession);
```

> [!NOTE]
> [More on Session Management](https://github.com/shahmal1yev/blueskysdk/wiki/Session-Management)

## Making a Request

Use the `BskyFacade` for clean and concise API requests:

```php
$profile = bskyFacade($client)->getProfile()
    ->actor($client->authenticated()->handle())
    ->send();

echo $profile->displayName(); // Type-safe response
```

### Casting Example

Access response data with type casting:

```php
/** @var \Carbon\Carbon $createdAt */
$createdAt = $profile->createdAt();
```

> [!NOTE]
> [Learn more about Casting](https://github.com/shahmal1yev/blueskysdk/wiki/Casting)

------

### Full Example

```php
$session = new CreateSessionResponse(json_encode(/* session json */, true));
$client = new Client('identifier', 'password', $session);

$profile = bskyFacade($client)->getProfile()
    ->actor($client->authenticated()->handle())
    ->send();

$createdAt = $profile->createdAt();
```

> [!NOTE]
> [More Examples](https://github.com/shahmal1yev/blueskysdk/wiki/Examples)