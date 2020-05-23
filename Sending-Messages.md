Bots send messages to deliver information and present an interface for their functionality. Botter can send messages in several different ways, depending on the type (Text, Photo, etc.) and number of messages that will be sent.<br>
There are only 4 High Level method to send request; `say()`, `reply()`, `type()` and `typeAndWait()`.<br>
Other types like photo message, video message and... should be sent with `Request Builder` (We'll talk about that later)

***

## Basic Methods
As mentioned, `say()`, `reply()`, `type()` and `typeAndWait()` are botter high level methods.
```php
// Send a message to user
$botter->say("Hello Botter");

// Send a message to user and reply to message
$botter->reply("Hello Again!");

// Send "Is typing..." action until next request
$botter->type();

// Send "Is typing..." action and block program for 2 seconds
$botter->typeAndWait(2);
```

## Request Builder
`Request Builder` is a powerful tool in Botter and help you to send custom request to Telegram.<br>
#### Basic Example
```php
$config = [
     'token' => "YOUR_BOT_TOKEN"
];
$botter = BotterFactory::create($config);

$botter->buildRequest("forwardMessage")
        ->chat_id(2004201234)
        ->from_chat_id(-32413451234123)
        ->message_id(32)
        ->send();

$botter->buildRequest("sendMessage")
        ->chat_id(2004201234)
        ->text("Hello!")
        ->reply_to_message_id(32)
        ->send();
```
#### Uploadable resources
Some Telegram API methods, such as `sendPhoto` or `sendVideo`, need to receive an input file.<br>
You can pass your file URL, or an existing file_id or even just a path to your file in local.
```php
// Send photo with an existing file_id
$botter->buildRequest("sendPhoto")
        ->chat_id(2004201234)
        ->photo("xxxxxxxxxxxx")
        ->send();

// Send photo from an URL
$botter->buildRequest("sendPhoto")
        ->chat_id(2004201234)
        ->photo("https://raw.githubusercontent.com/ffb255/botter/master/resources/github/logo.png")
        ->send();

// Send a photo from your local drive, with a path to file.
// Botter automatically detect your file and convert your input path to a file
$botter->buildRequest("sendPhoto")
        ->chat_id(2004201234)
        ->photo("path/to/file.png")
        ->send();
```
#### Bulk add data to request
You can also pass am array as necessary data for method.
```php
$botter->buildRequest("sendVideo")->addData([
    "chat_id" => 2004201234,
    "video"   => "http://commondatastorage.googleapis.com/gtv-videos-bucket/sample/BigBuckBunny.mp4",
])->send();
```