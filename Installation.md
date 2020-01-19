## Setup your Bot
1. Go to [@BotFather](https://t.me/BotFather) and create your bot (don't forget to remember your bot token)
2. Botter works with webhook. So you need to set a webhook for your bot. It's easy!
     1. Create a file (for example `bot.php`) in your machine. Your file should accessible through a public URL (SSL required).
     2. Open [https://api.telegram.org/bot[YOUR_BOT_TOKEN]/setwebhook?url=https://site.com/bot.php](https://api.telegram.org/bot[YOUR_BOT_TOKEN]/setwebhook?url=https://site.com/bot.php) and set webhook for your bot. Don't forget to replace `[YOUR_BOT_TOKEN]` with your token and `https://site.com/bot.php` with your `bot.php` public url.
## Installation
### Composer (Recommended):
You can install botter with [Composer](https://getcomposer.org/):
```
composer require ffb255/botter
```
### From Repo (Clone):
Or clone botter repository from github:
```
git clone https://github.com/ffb255/botter
```
Then move to created directory and install packages with composer:
```
cd botter
composer install
```
