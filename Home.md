-### [index.php](https://github.com/VKCOM/bot-example-php/blob/master/html/index.php)
+### [index.php](https://github.com/VKCOM/bot-example-php/blob/master/www/index.php)
 Обработка событий Callback API. В нашем примере обрабатываются два события:
 - *confirmation* — уведомление для подтверждения адреса сервера;
 - *new_message* — уведомление о входящем сообщении. 

<?php
define('BOT_BASE_DIRECTORY', '/var/www');
define('BOT_LOGS_DIRECTORY', BOT_BASE_DIRECTORY.'/logs');
define('CALLBACK_API_CONFIRMATION_TOKEN', '8fdcdf0f'); //Строка для подтверждения адреса сервера из настроек Callback API
define('VK_API_ACCESS_TOKEN', 'hagrtsgah'); //Ключ доступа сообщества
