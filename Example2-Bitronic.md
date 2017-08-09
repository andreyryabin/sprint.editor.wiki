# Пример интеграции с Битроник #

Пример интеграции любезно предоставил Павел Базилевский

## Устанавливаем модуль ##
![2017-08-08_19-21-49.png](https://bitbucket.org/repo/adr668/images/3464061602-2017-08-08_19-21-49.png)

Создаем свойство редактор блоков для нужного инфоблока

## Переносим редактор на вкладку детального описания ##

Выделим на вкладке доп поле и увидим название нашего свойства 
![2017-08-08_20-10-01.png](https://bitbucket.org/repo/adr668/images/4003082917-2017-08-08_20-10-01.png)

![2017-08-08_20-10-54.png](https://bitbucket.org/repo/adr668/images/1367070282-2017-08-08_20-10-54.png)

Теперь нажмите на вкладку раздел и перетащите появившееся доступное поле
![2017-08-08_20-14-55.png](https://bitbucket.org/repo/adr668/images/3247469930-2017-08-08_20-14-55.png)

![2017-08-08_20-15-36.png](https://bitbucket.org/repo/adr668/images/1007925981-2017-08-08_20-15-36.png)

## Вставляем код свойства модуля в раздел каталога ##
Пройдите по пути в шаблоне сайта и откройте файл section.php

![2017-08-08_19-56-23.png](https://bitbucket.org/repo/adr668/images/2921048382-2017-08-08_19-56-23.png)

Вставляем код

```
#!php

<div class="inner_wrapper">
    <div class="group_description_block top">
        <?$APPLICATION->IncludeComponent("sprint.editor:blocks", ".default", array(
            'IBLOCK_ID' => $arParams['IBLOCK_ID'],
            'SECTION_ID' => $arCurSection['ID'],
            'PROPERTY_CODE' => 'UF_EDITOR1',
        ),$component,array(
            'HIDE_ICONS' => 'Y'
        ))?>
    </div>
</div>
```

![2017-08-08_20-00-50.png](https://bitbucket.org/repo/adr668/images/796651264-2017-08-08_20-00-50.png)

Учтите, что вы должны в коде прописать название свойства, на примере свойство «UF_EDITOR1»

Вставляем код на детальную карточку товара

		
```
#!php
<div class="desc" itemprop="description">
	<?= $arResult['DETAIL_TEXT'] ?>
	<?$APPLICATION->IncludeComponent(
		"sprint.editor:blocks",
		".default",
		Array(
		    "ELEMENT_ID" => $arResult["ID"],
		    "IBLOCK_ID" => $arResult["IBLOCK_ID"],
		    "PROPERTY_CODE" => "EDITOR1",
		    "USE_JQUERY" => "N",
		    "USE_FANCYBOX" => "N",
		),
		$component,
		Array(
		    "HIDE_ICONS" => "Y"
		)
	);?>
</div>

```


Переходим по пути в шаблоне на картинке и вставляем код 
![2017-08-08_21-04-36.png](https://bitbucket.org/repo/adr668/images/116976222-2017-08-08_21-04-36.png)

Проверяем что все работает
![2017-08-08_21-10-48.png](https://bitbucket.org/repo/adr668/images/788873351-2017-08-08_21-10-48.png)

Убираем свойства из характеристик товара

Переходим в режим редактирования и заходим в редактирование компонента «каталог»
Выделяем название свойства как на картинке «Редактор блоков» (удерживая зажатым кнопку ctrl)
![2017-08-08_21-12-15.png](https://bitbucket.org/repo/adr668/images/3596665136-2017-08-08_21-12-15.png)


Все радуемся работающему сайту
![2017-08-08_21-10-08.png](https://bitbucket.org/repo/adr668/images/2196348290-2017-08-08_21-10-08.png)