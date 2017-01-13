## Подключение компонента sprint.editor:blocks ##


Способ 1 - вы знаете что у заданного элемента есть поле с редактором блоков и отображаете его

```
<?$APPLICATION->IncludeComponent("sprint.editor:blocks", ".default", array(
    'IBLOCK_ID' => 29,
    'ELEMENT_ID' => 2994,
    'PROPERTY_CODE' => 'EDITOR1',
),false,array(
    'HIDE_ICONS' => 'Y'
))?>
```

Способ 2 - вы знаете что у заданного элемента есть поле с редактором блоков, а может даже несколько и отображаете их все

```
<?$APPLICATION->IncludeComponent("sprint.editor:blocks", ".default", array(
    'IBLOCK_ID' => 29,
    'ELEMENT_ID' => 2994,
),false,array(
    'HIDE_ICONS' => 'Y'
))?>
```


Способ 3 - вы самостоятельно получили содержимое поля редактора блоков и отображаете его
```
<?$APPLICATION->IncludeComponent("sprint.editor:blocks", ".default", array(
    'JSON' => '[]',
),false,array(
    'HIDE_ICONS' => 'Y'
))?>
```