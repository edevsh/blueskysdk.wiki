## Important
The SDK is under development, so please follow these steps carefully to ensure proper installation.

## Step 1: Add BlueSky SDK to Your composer.json

Manually add the BlueSky SDK dependency to your `composer.json` file:

```json
"requires": {
    "shahmal1yev/blueskysdk": "^1.4.2-beta"
}
```

## Step 2: Install Dependencies

Run the following command to install the BlueSky SDK:

```bash
composer install
```

## Step 3: Validate Installation
To confirm the SDK is installed correctly, run this code snippet:
```php
require 'vendor/autoload.php';

use Atproto\Client;

$client = new Client();
echo "BlueSky SDK successfully installed!";
```
