`withKeyboard()` and `withInlineKeyboard()` help you to build keyboards in the simplest way possible.<br>
## Normal Keyboard
To attach a keyboard to your message, just chain `withKeyboard()` before your outgoing message.<br>
`withKeyboard()` accept a parameter (an Array of Array of Buttons)<br>
You will understand better with an example:
```php
use ffb255\Botter\Keyboards\Button;

$botter = BotterFactory::create("YOUR_BOT_TOKEN");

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

**Important!** Dont forget to import `Button` to your project with `use ffb255\Botter\Keyboards\Button`.

### Assign action to button
There are two different action that you can assign to your buttons. `Request Location` and `Request Phone Number`.