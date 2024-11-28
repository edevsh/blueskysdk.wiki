## Extending SDK

### Implement New Endpoint Lexicon

Extend the `APIRequest` and implement `LexiconContract` on new implemented class.

- Extend `APİRequest` class for all the endpoint lexicons 
- Implement `LexiconContract` when implemented class is template of a lexicon
- Use `AuthenticatedEndpoint` trait for authentication required endpoint lexicons

```php
<?php

class GetProfile extends APIRequest implements LexiconContract
{

}

```

#### Implement Signed Methods

- **nsid()**: Each lexicon has an [NSID](https://atproto.com/specs/nsid). In BlueSky implementation this equals to path of the endpoint path with dot notation. For this reason you have this method on `AuthenticatedEndpoint` and it returns the required value dynamically (just make sure you save the new lexicon template on the right place/namespace). If exist difference between path and NSID of the lexicon then override it and implement the correct way:

```php
public function nsid(): string {
    return "path.to.nsid.with.dot.notation";
}
``` 

- **__toString()** and **jsonSerialize()**: Each lexicon can be serialize as a `string` or JSON. This means you can pass each lexicon as the first argument to `json_encode()` or `json_decode()` for see plain state. This info may can help also you at debugging.