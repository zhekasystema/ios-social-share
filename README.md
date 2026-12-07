# iPhone Social Share Buttons for WordPress

Легкий WordPress-плагин с кнопками VK, Telegram, MAX, Одноклассники и WhatsApp в стиле iPhone.

![Скриншот кнопок](assets/screenshot.png)

## Возможности

- 5 кнопок для распространения ссылок.
- В админке можно включать и выключать любую кнопку.
- Счетчики показывают уникальные нажатия.
- В админке есть компактная статистика кликов по статьям и кнопкам.
- Иконки хранятся локально, без CDN и сторонних библиотек.
- Легкий код без внешних сервисов и API.
- Поддержка PHP-шаблона и shortcode.

## Установка

1. Скопируйте папку `ios-social-share` в:

```
wp-content/plugins/
```

2. Активируйте **iPhone Social Share Buttons** в WordPress.
3. Настройте кнопки в **Настройки → iPhone Social Share**.

Вывод в PHP-шаблоне:

```php
<?php ios_social_share(); ?>
```

Или через shortcode:

```
[ios_social_share]
```

## Лицензия

[GPL-2.0-or-later](LICENSE), как принято для плагинов WordPress.

---

## English

A lightweight WordPress plugin with iPhone-style share buttons for VK, Telegram, MAX, Odnoklassniki and WhatsApp.

- 5 share buttons, each can be turned on or off in the admin panel.
- Unique click counters per post and network (anonymous visitors via a random cookie ID, IPs stored only as an HMAC hash), plus compact click stats in the admin.
- Icons are bundled locally: no CDN, no third-party JS, no external APIs.
- Output via the PHP function `ios_social_share()` or the shortcode `[ios_social_share]`.

**Install:** copy the `ios-social-share` folder to `wp-content/plugins/`, activate **iPhone Social Share Buttons**, then configure it in **Settings → iPhone Social Share**.

License: [GPL-2.0-or-later](LICENSE).

---

## Автор · Author

Evgeny Fed · [zhekasystema.ru](https://zhekasystema.ru) · GitHub: [zhekasystema](https://github.com/zhekasystema)
