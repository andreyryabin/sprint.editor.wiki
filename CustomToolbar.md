# Кастомизация панели со списком блоков  #

Для кастомизации кнопок блоков, помимо полной замены их содержимого через параметр button


sp-x-btn sp-x-btn-text

Предварительные действия:

Сделайте файл с пользовательскими настройками, например local/admin/sprint.editor/settings/mysite.php
Сделайте файл со стилями local/admin/sprint.editor/settings/mysite.css 
(имя css-файла должно быть таким же как и у файла с настройками, чтобы он подлючился автоматически)
 
Подключите файл с настройками к редактору (в свойстве инфоблока или highload-блока)

## Пример: меняем стили кнопок
Задавайте произвольные стили кнопками, 
начиная с версии редактора 4.0.0 каждая кнопка имеет свой css-класс с именем блока в названии
sp-x-btn-БЛОК

```css
.sp-x-btn.sp-x-btn-text {
    background: #0b65c3;
    color: #fff;
    width: 100px;
}

.sp-x-btn.sp-x-btn-image {
    background: #995aca;
    color: #fff;
    width: 100px;
}
```

картинка 1

## Пример: меняем содержимое кнопки

Сделайте иконки блоков и укажите их в параметре button, он полностью заменит html-содержимое кнопки

```php

$settings = array(
    'title' => 'Пример настройки',

    'block_configs' => [
        'lists' => [
            'button' => 'Список<br/><img height="30px" src="/local/admin/sprint.editor/settings/icons/lists.png">',
        ],
        'htag' => [
            'button' => 'Заголовок<br/><img height="30px" src="/local/admin/sprint.editor/settings/icons/htag.png">',
        ],
    ],
);
```

картинка 2


## Пример: меняем состав блоков и их группы
```php

$settings = array(
    'title' => 'Пример настройки',

    'block_configs' => [
        'lists' => [
            'button' => 'Список<br/><img height="30px" src="/local/admin/sprint.editor/settings/icons/lists.png">',
        ],
        'htag' => [
            'button' => 'Заголовок<br/><img height="30px" src="/local/admin/sprint.editor/settings/icons/htag.png">',
        ],
    ],
    'block_toolbar' => [
        [
            'title'  => 'Блоки1',
            'blocks' => [
                'htag',
                'lists',
            ],
        ],
        [
            'title'  => 'Блоки2',
            'blocks' => [
                'image',
                'text',
            ],
        ],
    ],
);
```
картинка 3
