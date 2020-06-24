## 1- Chunk keyboard buttons
Consider you've 10 cities name (as an array of strings) and you need to convert them to keyboard (inline or normal keyboard) 3 by 3 (maximum 3 buttons in each row)
```php
$cities = ["Berlin", "Tehran", "Vancouver", "Ontario", "The Hague", "Isfahan", "Paris", "Frankfurt", "London", "Barcelona"];

$buttons = [];
foreach ($citiesas $city) {
   $buttons[] = Button::create($city)->add();
}

$botter->withKeyboard(
   array_chunk($buttons, 3)
)->say("Choose your city");
```