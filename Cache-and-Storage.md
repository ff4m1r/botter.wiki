In a production chatbot, you may need to store & retrieve millions of temporary key & value which hasn't enough worthiness to save into the database.<br>
So you can easily use Cache systems like Reids (uses RAM, by default) or other cache systems. Anyway, botter provides an internal filesystem cache interface (JSON file) for those who can't install third-party software like Redis or Memcached.

## Switching between cache drivers
By default, Botter uses filesystem cache driver (`ffb255\Botter\Cache\Drivers\JsonCache`).<br>
This driver uses your machine's Hard drive, So depending on your Hard type (SSD or HDD), you may have different processing speeds.<br>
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

So what's different?
... (soon)...
