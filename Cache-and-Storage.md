In a production chatbot, you may need to store & retrieve millions of temporary key & value which hasn't enough worthiness to save into the database.<br>
So you can easily use Cache systems like Reids (uses RAM, by default) or other cache systems. Anyway, botter provides an internal filesystem cache interface (JSON file) for those who can't install third-party software like Redis or Memcached.

## Switching between cache drivers
By default, Botter uses filesystem cache driver (`ffb255\Botter\Cache\Drivers\JsonCache`).<br>
This driver uses your machine's Hard drive, So depending on your storage type (SSD or HDD), you may have different processing speeds.<br>
We **STRONGLY** recommend you to use another driver like botter's built-in Redis driver (which uses your RAM; so brings you better speed)<br><br>
You can pass a driver when creating your botter instance with `BotterFactory::create()`
```php
use ffb255\Botter\BotterFactory;
use ffb255\Botter\Cache\Drivers\RedisCache;

// Replace "YOUR_BOT_TOKEN" with your token
$config = [
     'token' => "YOUR_BOT_TOKEN"
];
// There are two cache driver in botter: JsonCache() (default) and RedisCache()
// Also you can add your custom driver (implement ffb255\Botter\Interfaces\CacheInterface)
$botter = BotterFactory::create($config, new RedisCache());
```

## Cache levels
Botter provides different cache level:
* `userStorage()`: Saves data for current user
* `chatStorage()`: Saves data for current chat (group, private etc.)
* `globalStorage()`: Saves data globally
* `conversationStorage()`: Saves data in current conversation

So what's different?<br>
Each level can be considered as a namespace or scope. So when you use `userStorage()` you save your data in user scope (each telegram user has their own namespace in this cache level)<br>

## `save()`, `get()`, `delete()`, `exists()`
All cache levels provides these function to interact with data.
* `save($key, $value)`: save `$value` in `$key` into target scope
* `get($key)`: returns `$key` underlying value from target scope
* `delete($key)`: deletes `$key` from target scope
* `exists($key)`: returns bool, checks wheather your `$key` exists in this scope or not
```php
require_once "vendor/autoload.php";

use ffb128\Botter\BotterFactory;

// Botter
$botter = BotterFactory::create("844762150:AAEva-Wp20GhxcGIia3t67vdYFluUYuP6SI");

// Set
$botter->userStorage()->save("x", "value only for this user (not useable for another user)");
$botter->chatStorage()->save("x", "value only in this chat");
$botter->globalStorage()->save("x", "vaule that accessible everywhere (any chat)");

// Get
$botter->userStorage()->get("x"); // returns: value only for this user (not useable for another user)
$botter->chatStorage()->get("x"); // returns: value only in this chat
$botter->globalStorage()->get("x"); // returns: vaule that accessible everywhere (any chat)

// Exists
$botter->userStorage()->exists("x"); // returns: true (exists)
$botter->userStorage()->exists("y"); // returns: false (not exists)

// Delete
$botter->chatStorage()->exists("x"); // retruns: true (exists)
$botter->chatStorage()->delete("x"); // deletes this key from chatStorage() level
$botter->chatStorage()->exists("x"); // retruns: false (not exists)
```
**Don't forget:** You can only cache string, bool and numbers (int etc..). To store other types like an array, you can serialize them to string before inserting to cache.