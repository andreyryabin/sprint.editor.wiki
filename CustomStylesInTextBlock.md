# Подключаем список стилей в текстовом блоке с редактором trumbowyg. #

В стандартном текстовом блоке подключен визуальный редактор [trumbowyg](https://alex-d.github.io/Trumbowyg/) 

![Selection_021.png](https://bitbucket.org/repo/adr668/images/2635005625-Selection_021.png)

Можно сделать для него выпадающий список стилей, чтобы получить любое оформление текста, например такое

![Selection_022.png](https://bitbucket.org/repo/adr668/images/1751585415-Selection_022.png)


1) Сделайте файл с пользовательскими настройками, например 
local/admin/sprint.editor/settings/text-styles.php

с содержимым 

```php

$settings = [
    'title' => 'local/text-styles.php',
    'block_settings' => [
        'text' => [
            'csslist' => [
                'type'  => 'hidden',
                'value' => [
                    'sp-text-1' => 'Стиль 1',
                    'sp-text-2' => 'Стиль 2',
                    'sp-text-3' => 'Стиль 3',
                ],
            ],
        ],
    ],
];


```

2) Положите рядом css-файл в котором задано нужно оформление для css-классов
local/admin/sprint.editor/settings/text-styles.css


```css
.sp-text-1 {
    background: #a55;
    color: #fff;

}

.sp-text-2 {
    background: #5a5;
    color: #fff;
}

.sp-text-3 {
    background: #55a;
    color: #fff;
}


```

3) Подключите файл настроек к свойству с редактором

![Selection_023.png](https://bitbucket.org/repo/adr668/images/2010658832-Selection_023.png)

![Selection_024.png](https://bitbucket.org/repo/adr668/images/672205273-Selection_024.png)

4) Сохраните свойство редактора и обновите страницу на которой редактировали элемент

в админке у текстового блока появится выпадающий список стилей, которым можно украсить ваш текст


5) файл со стилями local/admin/sprint.editor/settings/text-styles.css автоматически подключается только в админке редактора, в публичной части подключите его в ручную, например в шаблоне сайта
   так
```php
\Bitrix\Main\Page\Asset::getInstance()->addCss('/local/admin/sprint.editor/settings/text-styles.css');
```
или так
```php
$APPLICATION->SetAdditionalCSS('/local/admin/sprint.editor/settings/text-styles.css');
```
или так
```php
<link href="/local/admin/sprint.editor/settings/text-styles.css" rel="stylesheet" />
```


Это базовый способ добавить оформление станадартному текстовому блоку и если его недостаточно 
можно:

1) сделать копию текстового блока, положив его в папку /local/admin/sprint.editor/blocks/text/
и править его на усвое усмотрение

2) Заменить его на любой другой визуальный редактор, например ckeditor
https://bitbucket.org/andrey_ryabin/sprint.editor/wiki/CkeditorInTextBlock

3) Сделать свой блок https://bitbucket.org/andrey_ryabin/sprint.editor/wiki/CustomBlocks
