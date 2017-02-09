## Последние обновления ##
### 1.0.7 ###
1. Добавлен блок "Видео Coub"
2. Исправление ошибок для кодировки windows-1251 (автор Евгений Стещенко)

Все обновления: [https://bitbucket.org/andrey_ryabin/sprint.editor/wiki/Updates](https://bitbucket.org/andrey_ryabin/sprint.editor/wiki/Updates)

## Установка модуля ##

Установите модуль "Редактор для контент-менеджеров" (sprint.editor) через маркетплейс

В настройках свойств инфоблоков и hightload-блоков появится новый тип свойства - "Редактор блоков"

Создайте свойство с этим типом, например EDITOR1 и переходите к редактированию элементов 

Подключите вывод блоков в публичной части 
(пример отображения в шаблоне компонента bitrix:news.detail)

```
<?$APPLICATION->IncludeComponent("sprint.editor:blocks", ".default", array(
    'IBLOCK_ID' => $arResult['IBLOCK_ID'],
    'ELEMENT_ID' => $arResult['ID'],
    'PROPERTY_CODE' => 'EDITOR1',
),false,array(
    'HIDE_ICONS' => 'Y'
))?>

```

Варианты подключения компонента: [https://bitbucket.org/andrey_ryabin/sprint.editor/wiki/Components](https://bitbucket.org/andrey_ryabin/sprint.editor/wiki/Components)



## Шаблоны для компонента ##

Вам конечно же не подойдут стандартные шаблоны блоков для отображения в публичке, 
вот список путей в которых компонент будет искать ваши шаблоны блоков: 

1. SITE_TEMPLATE_PATH/components/sprint.editor/blocks/{template_name}/{block_name}.php
2. SITE_TEMPLATE_PATH/components/sprint.editor/blocks/.default/{block_name}.php
3. local|bitrix/templates/.default/components/sprint.editor/blocks/{template_name}/{block_name}.php
4. local|bitrix/templates/.default/components/sprint.editor/blocks/.default/{block_name}.php
5. local|bitrix/components/sprint.editor/blocks/templates/{template_name}/{block_name}.php
6. local|bitrix/components/sprint.editor/blocks/templates/.default/{block_name}.php

здесь {template_name} - это шаблон компонента, а {block_name} - название блока

**шаблоны блоков лучше скопировать, чтобы не затерлись при обновлении** 

## Создание новых блоков ##

Пусть это будет пока секретом, но можете заглянуть в 
/bitrix/admin/sprint.editor/blocks/

сторонние блоки можно размещать в 
/bitrix/admin/sprint.editor/my/
желательно использовать префикс my_*

## Совместимость ##
Совместимость от версии к версии будет сохраняться со структурой блоков, шаблонами блоков и классами использующимися внутри этих шаблонов. 

Структура блоков: [https://bitbucket.org/andrey_ryabin/sprint.editor/wiki/Structure](https://bitbucket.org/andrey_ryabin/sprint.editor/wiki/Structure)

## Полезные ссылки ##

Форма для вопросов и предложений 
[https://bitbucket.org/andrey_ryabin/sprint.editor/issues/new](https://bitbucket.org/andrey_ryabin/sprint.editor/issues/new)

Страничка модуля в маркетплейсе 
[http://marketplace.1c-bitrix.ru/solutions/sprint.editor/](http://marketplace.1c-bitrix.ru/solutions/sprint.editor/)

Скачать модуль (сюда будут выкладываться релизы)
[https://yadi.sk/d/GN5OicOB3BHGad](https://yadi.sk/d/GN5OicOB3BHGad)