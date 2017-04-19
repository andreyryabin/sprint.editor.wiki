## Подключение компонента sprint.editor:blocks ##


Вы подключили редактор к элементам инфоблока 

```
<?$APPLICATION->IncludeComponent("sprint.editor:blocks", ".default", array(
    'IBLOCK_ID' => 29,
    'ELEMENT_ID' => 2994,
    'PROPERTY_CODE' => 'EDITOR1',
),false,array(
    'HIDE_ICONS' => 'Y'
))?>
```

Вы подключили редактор к элементам инфоблока и не указали код свойства редактора - тогда компонент сам найдет все редакторы у этого элемента и отобразит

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