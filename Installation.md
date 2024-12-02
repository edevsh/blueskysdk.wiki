## Important
The SDK is under development, so please follow these steps carefully to ensure proper installation.

## Step 1: Add BlueSky SDK to Your composer.json

Run the command:

```bash
composer require shahmal1yev/blueskysdk:"^1.4.3@beta"
```


## Step 2: Validate Installation
To confirm the SDK is installed correctly, run this code snippet:
```php
require 'vendor/autoload.php';

use Atproto\Client;

$client = new Client();
echo "BlueSky SDK successfully installed!";
```
