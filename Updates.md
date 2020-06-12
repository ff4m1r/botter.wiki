Updates are an essential topic in a messaging platform like Telegram. Incoming updates in Botter contain information about the incoming request (such as User, Message, Chat, etc..)

## Getting Start
You can access updates with `getUpdate()` in `Botter` object.<br>
Let’s start things with an example:
```php
$config = [
     'token' => "YOUR_BOT_TOKEN"
];
$botter = BotterFactory::create($config);

$first_name = $botter->getUpdate()->getMessage()->getFrom()->getFirstName();
$chat_id    = $botter->getUpdate()->getMessage()->getChat()->getId();
$message_id = $botter->getUpdate()->getMessage()->getMessageId();
```
As you can see, access to updates in botter is easy. Botter uses `Json Mapper` to provide an OOP developer friendly coding style.<BR>

## Interact with Updates
Since Botter follows OOP, you can also use the `get`, `is`, `set` and `unset` methods to interact with updates.
### `get()`
`get` return the value of requested field (It can be `string`, `int` or even a field object)
```php
if( $botter->getUpdate()->isChannelPost() ){
    // It's a channel post!
}
```
### `is()`
`is` used to check whether request field exists in update or not  
```php
if( $botter->getUpdate()->isChannelPost() ){
    // It's a channel post!
}

if( $botter->getUpdate()->getMessage()->isPhoto() ){
    // It's a photo message!
}
```
### `set()` and `unset()`
`set()` and `unset()` can assign your custom value in your requested update field. These methods are not common to use, but it does help you sometimes.
```php
// Assign new value to message text
$botter->getUpdate()->getMessage()->setText("New Message Text");
// Remove text from incoming update
$botter->getUpdate()->getMessage()->unsetText();
```

## How can I find update fields?
Check [Offical Telegram Bot API](https://core.telegram.org/bots/api)<br>
Also, [@JsonDumpBot](https://t.me/JsonDumpBot) is a good robot and helps you to find enough information about updates structure.

## Method vs Properties (Advanced Topic)
In botter, you can access to update fields with either methods or properties. But there are some small differences in usage.<br>
When you use methods (like `$botter->getUpdate()->getMessage()->getText()`) if there isn't any message in updates (some updates contains non-message field like `InlineQuery`), your script generates exception about accessing `getText()` on null. **Why?**<br><br>
It's because there isn't any message in the incoming update, so `getMessage()` returns null instead of `Message` object.<br>
It means you should check whether your message carries a message or not, then access to `Message` fields like `text` (`getText()`)
```php
if ($botter->getUpdates()->isMessage()) {
   $text = $botter->getUpdates()->getMessage()->getText();
}
```
It's useful when you are going to build a principled chatbot and helps you to keep flow under control.<br><br>
**Lazy programmers** like me can uses properties instead of methods.
```php
$botter->getUpdates()->message->text;
```
properties can chain in null values and doesn't generate any exception. So if you access them through a wrong chain, they just return `null` as the result.