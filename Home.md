# Редактор для контент-менеджеров (1С-Битрикс) #

* Маркетплейс 1с-Битрикс: [http://marketplace.1c-bitrix.ru/solutions/sprint.editor/](http://marketplace.1c-bitrix.ru/solutions/sprint.editor/)
* Обновления: [http://marketplace.1c-bitrix.ru/solutions/sprint.editor/#tab-log-link](http://marketplace.1c-bitrix.ru/solutions/sprint.editor/#tab-log-link)
* Документация: [https://bitbucket.org/andrey_ryabin/sprint.editor/wiki/Home](https://bitbucket.org/andrey_ryabin/sprint.editor/wiki/Home)
* Все статьи по редактору: [https://dev.1c-bitrix.ru/search/?tags=sprint.editor](https://dev.1c-bitrix.ru/search/?tags=sprint.editor)
* Трекер задач: [https://bitbucket.org/andrey_ryabin/sprint.editor/issues?status=new&status=open](https://bitbucket.org/andrey_ryabin/sprint.editor/issues?status=new&status=open)
* Создать задачу: [https://bitbucket.org/andrey_ryabin/sprint.editor/issues/new](https://bitbucket.org/andrey_ryabin/sprint.editor/issues/new)
* Демо версия: [https://yadi.sk/d/2MGbUEhw3H4YTN](https://yadi.sk/d/2MGbUEhw3H4YTN)
* Варианты подключения компонента: [https://bitbucket.org/andrey_ryabin/sprint.editor/wiki/Components](https://bitbucket.org/andrey_ryabin/sprint.editor/wiki/Components)
* Настройки редактора: [https://bitbucket.org/andrey_ryabin/sprint.editor/wiki/Settings](https://bitbucket.org/andrey_ryabin/sprint.editor/wiki/Settings)
* Пример интеграции с Аспро:Оптимус [https://bitbucket.org/andrey_ryabin/sprint.editor/wiki/Example1-AsproOptimus](https://bitbucket.org/andrey_ryabin/sprint.editor/wiki/Example1-AsproOptimus)
* Установка демо-версии: [https://bitbucket.org/andrey_ryabin/sprint.editor/wiki/edit/DemoVersion](https://bitbucket.org/andrey_ryabin/sprint.editor/wiki/edit/DemoVersion)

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

Скопируйте шаблон в одну их этих директорий и редактируйте на свое усмотрение, скоированные шаблоны не затрутся при обновлении.


## Создание новых блоков ##

Пусть это будет пока секретом, но можете заглянуть в 
/bitrix/admin/sprint.editor/blocks/

сторонние блоки можно размещать в 
/bitrix/admin/sprint.editor/my/
желательно использовать префикс my_*

## Совместимость ##
Совместимость от версии к версии будет сохраняться со структурой блоков, шаблонами блоков и классами использующимися внутри этих шаблонов.