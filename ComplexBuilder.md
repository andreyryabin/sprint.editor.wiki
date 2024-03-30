# Конструктор составных блоков





Вы можете описать настройки блоков по ключу в котором они сохраняются внутри составного

допустим у вас составной блок с двумя контейнерами


```javascript
sprint_editor.registerBlock('complex_2_container', function ($, $el, data) {
    var areas = [
        {
            "blockName": "container",
            "dataKey": "container_abc",
            "container": ".sp-area-1"
        },
        {
            "blockName": "container",
            "dataKey": "container_xyz",
            "container": ".sp-area-2"
        }
    ];
//...
});

```

Тогда их настройки можно описать так

```php
$settings = [
    'complex_settings' => [

//название вашего составного блока
        'complex_2_container' => [


//dataKey для первого контейнера
            'container_abc'  => [
                'blocks' => [
                    'type'  => 'hidden',
                    'value' => [
                        'htag' => 'htag',
                        'text' => 'text',
                    ],
                ],
            ],
//dataKey для второго контейнера            
            'container_xyz' => [
                'blocks' => [
                    'type'  => 'hidden',
                    'value' => [
                        'htag' => 'image',
                        'text' => 'video',
                    ],
                ],
            ],
        ],

```