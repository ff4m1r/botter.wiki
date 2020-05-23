Events help you to filter incoming requests and do the appropriate operation.<br>
You will understand better with an example:
```php
use ffb255\Botter\BotterFactory;
use ffb255\Botter\Updates\Events\On;

$config = [
     'token' => "YOUR_BOT_TOKEN"
];
$botter = BotterFactory::create($config);

On::text("/start", function() use($botter){
     // Do Something
});
```
In the example above, when user send `/start` to your bot, Botter automatically call your [anonymous function](https://www.php.net/manual/en/functions.anonymous.php), and your bot send proper respond to user.<br>

## More with Text
There are many other events in Botter, But let's focus on `On::text($pattern, callable $thenDo, $ignoreForward = false)`. This function filter incoming request for Text messages. So whats `$pattern`, `$thenDo` and `$ignoreForward`?<br>
### `$pattern`
`$pattern` is a string, regex pattern or an array of strings.<br>
When you pass a string as `$pattern`, Botter checks whether the user text equal to your pattern or not:
```php
On::text("/start", function() use($botter){
     // User text is: "/start"
});
```
Or you can pass an array of strings:
```php
On::text(['hello', 'hi], function() use($botter){
     // User text is: "hello" or "hi"
});
```
As mentioned, you can pass a regex pattern. Don't forget to put your pattern between `{{` and `}}`:
```php
On::text("{{^git(hub|lab)\.com$}}", function() use($botter){
     // User text is: "github.com" or "gitlab.com"
});
```
Started from 1.2.0, you can also use parameters in the regex.
Put your parameters between `(` and `)` in your regex to create a [Capture Group](https://www.regular-expressions.info/refcapture.html). Botter automatically sends these parameters to you (You can add parameters as many as you want)
```php
On::text("{{^\/id ([0-9]+)$}}", function($id) use($botter){
    $botter->reply("Your ID is: {$id}");
});
```
<p align="center">
  <img src="http://up.vbiran.ir/uploads/39877159006558540763_regex-parameters.jpg">
</p>

### `$thenDo`
`$thenDo` is a [anonymous function](https://www.php.net/manual/en/functions.anonymous.php) and will be called by Botter when user input text equal to your pattern.
### `$ignoreForward`
`$ignoreForward` is a bool parameter and determines whether forward message need to match or not.

***

## Available Events
| Available Events                                              |
|---------------------------------------------------------------|
| `On::text($pattern, callable $thenDo, $ignoreForward = false)`|
| `On::forward ( callable  $thenDo )`                           |
| `On::audio ( callable  $thenDo )`                             |
| `On::animation ( callable  $thenDo )`                         |
| `On::game ( callable  $thenDo )`                              |
| `On::photo ( callable  $thenDo )`                             |
| `On::sticker ( callable  $thenDo )`                           |
| `On::video ( callable  $thenDo )`                             |
| `On::voice ( callable  $thenDo )`                             |
| `On::videoNote ( callable  $thenDo )`                         |
| `On::contact ( callable  $thenDo )`                           |
| `On::newMember ( callable  $thenDo )`                         |
| `On::leftMember ( callable  $thenDo )`                        |
| `On::channelPost ( callable  $thenDo )`                       |
| `On::groupChat ( callable  $thenDo )`                         |
| `On::privateChat ( callable  $thenDo )`                       |
| `On::callbackQuery ( $pattern , callable  $thenDo )`          |