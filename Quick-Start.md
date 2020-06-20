Let’s see a longer example to learn some of the methods that the library has to offer.
```php
<?php
require_once "vendor/autoload.php";

use ffb255\Botter\BotterFactory;
use ffb255\Botter\Keyboards\Button;
use ffb255\Botter\Updates\Events\On;

// Replace "YOUR_BOT_TOKEN" with your token
$config = [
     'token' => "YOUR_BOT_TOKEN",
     'name'  => "MyBotName"
];
$botter = BotterFactory::create($config);

// Match /start
On::text("/start", function() use($botter){
    $botter->reply("Welcome User!");
});

// Match "hello" or "hi" (Regex)
On::text("{{^(hello|hi)$}}", function() use($botter){
   $botter->say("Hello!");
});

// Match /foo or /bar
On::text(["/foo", "/bar"], function() use($botter){
   $botter->typeAndWait(1);
   $botter->say("Cool, foo or bar is ready");
});


// Working with Incoming Update
// You can access to incoming update with getUpdate() method
$first_name = $botter->getUpdate()->getMessage()->getFrom()->getFirstName();
$chat_id    = $botter->getUpdate()->getMessage()->getChat()->getId();
$message_id = $botter->getUpdate()->getMessage()->getMessageId();


// Build Custom Requests (According to Telegram documantion)
On::text("/photo", function() use($botter, $chat_id){
    // Sending Photo from url 
    $botter->buildRequest("sendPhoto")
            ->photo("https://raw.githubusercontent.com/ffb255/botter/master/resources/github/logo.png")
            ->chat_id($chat_id)
            ->send();
});

// Access cache storage
On::text("/ping", function() use($botter){
   // Assign "pongValue" to "pingKey" in Cache (in user storage)
   $botter->userStorage()->save("pingKey", "pongValue");
   // Retrieve pingKey value (from user storage)
   $value = $botter->userStorage()->get("pingKey"); // returns "pongValue"

   // Assign "pongValueInChat" to "pingKey" in Cache (in chat storage)
   $botter->userStorage()->save("pingKey", "pongValueInChat");
   // Retrieve pingKey value (from user storage)
   $value = $botter->userStorage()->get("pingKey"); // returns "pongValueInChat"

   // Send to user
   $botter->reply($value);
});
```
You should make sure that you understand what the code shown here does, take note on how methods are called and used and so on before proceeding. We will see all the available methods later on.