Updates are an important topic in a messaging platform like Telegram. Incoming updates in Botter contain information about incoming request (such as User, Message, Chat and etc..)
## Getting Start
You can access to updates with `getUpdates()` in `Botter` object.<br>
Let’s start things with an example to automate replies.
```php
$botter = BotterFactory::create("YOUR_BOT_TOKEN");

$first_name = $botter->getUpdate()->getMessage()->getFrom()->getFirstName();
$chat_id    = $botter->getUpdate()->getMessage()->getChat()->getId();
$message_id = $botter->getUpdate()->getMessage()->getMessageId();
```