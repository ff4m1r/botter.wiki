`withKeyboard()` and `withInlineKeyboard()` help you to build keyboards in the simplest way possible.<br>
## Normal Keyboard
To attach a keyboard to your message, just chain `withKeyboard()` before your outgoing message.<br>
`withKeyboard()` accept a parameter (an Array of Array of Buttons)<br>
You will understand better with an example:
```php
use ffb255\Botter\Keyboards\Button;

$config = [
     'token' => "YOUR_BOT_TOKEN"
];
$botter = BotterFactory::create($config);

$botter->withKeyboard([
    [
        Button::create("Button 1")->add(),
        Button::create("Button 2")->add(),
        Button::create("Button 3")->add(),
    ],
    [
        Button::create("Button 4")->add(),
        Button::create("Button 5")->add(),
    ],
    [
        Button::create("Button 6")->add(),
    ]
])->say("Here is your keyboard");
```
<p align="center">
  <img src="http://up.vbiran.ir/uploads/27858157770216034100_keyboard-preview.png">
</p>

**Important!** Don't forget to import `Button` to your project with `use ffb255\Botter\Keyboards\Button`.

### Assign action to Buttons
There are two different actions that you can assign to your buttons. `Request Location` and `Request Contact`
```php
$botter->withKeyboard([
    [
        Button::create("Send Your Location")->requestLocation()->add(),
        Button::create("Send Your Phone Number")->requestContact()->add(),
    ],
])->say("Here is your new keyboard");
```

***

## Inline Keyboard
As previous keyboard (normak keyboard), to build an Inline Keyboard, just chain `withInlineKeyboard()` your outgoing message.<br>
`withInlineKeyboard()` accept a parameter (an Array of Array of `InlineButton`)<br>
```php
use ffb255\Botter\Keyboards\InlineButton;

$config = [
     'token' => "YOUR_BOT_TOKEN"
];
$botter = BotterFactory::create($config);

$botter->withInlineKeyboard([
    [
        InlineButton::create("Search in Google")->url('https://google.com')->add(),  
        InlineButton::create("Open Github")->url('https://github.com')->add(),  
    ],
    [
        InlineButton::create("Visit Youtube")->url('https://youtube.com')->add(), 
    ]
])->say("Here is your Inline Keyboard");
```
<p align="center">
  <img src="http://up.vbiran.ir/uploads/2868615777033894990_inlinekeyboard-preview.png">
</p>

**Important!** Don't forget to import `InlineButton` to your project with `use ffb255\Botter\Keyboards\InlineButton`.

### Assign action to Inline Buttons
You can attach a URL to a button with `url()`, or cover a data with `data()`, or make a login button with `loginUrl()`
#### `url()`
```php
InlineButton::create("Open Github")->url('https://github.com')->add()
```
#### `data()`
```php
// Send data as callback query data
InlineButton::create("Send Sample Data")->data('sample_data')->add()
```
#### `loginUrl()`
```php
InlineButton::create("Login to example.com")->loginUrl('https://example.com/login/endpoint')->add()
```

***

## Attach keyboard to outgoing messages
You can attach keyboards to any supported outgoing message (`reply()`, `say()` or even `buildRequest()` for custom requests)
```php
// with say()
$botter->withKeyboard([
    [
        Button::create("Button 1")->add(),
        Button::create("Button 2")->add(),
    ],
])->say("Here is your keyboard in say()");

// with reply()
$botter->withKeyboard([
    [
        Button::create("Button 1")->add(),
        Button::create("Button 2")->add(),
    ],
])->reply("Here is your keyboard in reply()");

// with buildRequest()
$botter->withKeyboard([
    [
        Button::create("Button 1")->add(),
        Button::create("Button 2")->add(),
    ],
])->buildRequest("sendMessage")
     ->chat_id(2004201234)
     ->text("Here is your keyboard in buildRequest()")
     ->send();
```