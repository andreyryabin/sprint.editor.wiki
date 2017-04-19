## Подключение компонента sprint.editor:blocks ##


вы знаете что у заданного элемента инфоблока есть поле с редактором блоков и отображаете его

```
<?$APPLICATION->IncludeComponent("sprint.editor:blocks", ".default", array(
    'IBLOCK_ID' => 29,
    'ELEMENT_ID' => 2994,
    'PROPERTY_CODE' => 'EDITOR1',
),false,array(
    'HIDE_ICONS' => 'Y'
))?>
```

вы знаете что у заданного элемента инфоблока есть поле с редактором блоков, а может даже несколько и отображаете их все

```
<?$APPLICATION->IncludeComponent("sprint.editor:blocks", ".default", array(
    'IBLOCK_ID' => 29,
    'ELEMENT_ID' => 2994,
),false,array(
    'HIDE_ICONS' => 'Y'
))?>
```


Вы подключили редактор к разделам инфоблока с помощью пользовательского поля
```
#!php

<?$APPLICATION->IncludeComponent("sprint.editor:blocks", ".default", array(
    'IBLOCK_ID' => 123,
    'SECTION_ID' => 111,
    'PROPERTY_CODE' => 'UF_EDITOR1',
),false,array(
    'HIDE_ICONS' => 'Y'
))?>
```



вы самостоятельно получили содержимое поля редактора блоков (например у пользовательского поля) и отображаете его
```
<?$APPLICATION->IncludeComponent("sprint.editor:blocks", ".default", array(
    'JSON' => '[]',
),false,array(
    'HIDE_ICONS' => 'Y'
))?>
```



### Пример подключения редактора если он установлен в пользовательское поле категории инфоблока ###


```
#!php

\CModule::IncludeModule('iblock');
$aSection = \CIBlockSection::GetList(array(), array(
    'IBLOCK_ID' => 5,
    'ID' => 1
), false, array(
    'ID',
    'IBLOCK_ID',
    'UF_EDITOR1'
))->Fetch();


$APPLICATION->IncludeComponent("sprint.editor:blocks", ".default", array(
    'JSON' => $aSection['UF_EDITOR1'],
),false,array(
    'HIDE_ICONS' => 'Y'
));
```