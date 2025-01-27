### Create a Simple Post

Easily create and send a text-based post to BlueSky.

```php
// Forge a new post with simple text
$post = bskyFacade($client)->post()->text("Hello, BlueSky!");

// Send the post to the server
$createdRecord = bskyFacade()->createRecord()
    ->record($post) // Include the forged post
    ->repo($client->authenticated()->did()) // Specify the authenticated user's DID
    ->collection($post->nsid()) // Use the appropriate collection namespace
    ->send();

// Output the URI of the created post
echo $createdRecord->uri();
```

### Create a Post with an Image

Embed images into your posts for enhanced visual appeal.

```php
use \Atproto\Lexicons\App\Bsky\Embed\Collections\ImageCollection;
use \Atproto\Lexicons\App\Bsky\Embed\Image;

// Upload an image to the server
$uploadedBlob = bskyFacade($client)->uploadBlob()
    ->blob('/path/to/image.jpg') // Specify the image path
    ->send()
    ->blob(); // Retrieve the uploaded blob metadata

// Forge a post embedding the uploaded image
$post = bskyFacade()->post()
    ->text("Hello, BlueSky with an image!")
    ->embed(bskyFacade()->imagesEmbed(
       bskyFacade()->image($uploadedBlob, 'Image description')
    ));

// Send the post and log the URI
$createdRecord = bskyFacade()->createRecord()
    ->record($post)
    ->repo($client->authenticated()->did())
    ->collection($post->nsid())
    ->send();

echo $createdRecord->uri();
```

### Create a Post with External Links

Add external links with thumbnails for informative posts.

```php
// Upload an image for the link preview
$uploadedBlob = bskyFacade($client)->uploadBlob()
    ->blob('/path/to/image.jpg')
    ->send()
    ->blob();

// Forge external link details
$external = bskyFacade()->externalEmbed(
    'https://example.com', // Link URL
    'Example Website',    // Link title
    'A description of the website.' // Link description
)->thumb($uploadedBlob); // Add the uploaded image as a thumbnail

// Forge a post including the external link
$post = bskyFacade()->post()
    ->text("Check out this website!")
    ->embed($external);

// Send the post and retrieve the URI
$createdRecord = bskyFacade()->createRecord()
    ->record($post)
    ->repo($client->authenticated()->did())
    ->collection($post->nsid())
    ->send();

echo $createdRecord->uri();
```

### Search Posts

Search for posts on BlueSky using keywords or filters.

```php
// Perform a keyword search on posts
$response = bskyFacade()->searchPosts('keyword')
    ->send();

// Loop through and display the search results
foreach ($response->posts() as $post) {
    echo $post->record()->text() . "\n";
}
```

### GetTimeline

Get a view of the requesting account's home timeline.

```php
$feed = bskyFacade($client)->getTimeline()
    ->limit(10)
    ->send()
    ->feed();

foreach($feed as $entry) {
    echo sprintf("Created by %s at %s" . PHP_EOL,
        $entry->post()->author()->handle(),
        $entry->post()->indexedAt()->format('d/m/Y H:i:s')
    );
}
```
