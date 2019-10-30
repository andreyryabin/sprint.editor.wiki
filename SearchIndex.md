```php

        AddEventHandler('sprint.editor', 'OnGetSearchIndex', function ($value, $search) {
            foreach ($value['blocks'] as $key => $val) {
                if ($val['name'] == 'my_custom_text') {
                    $search .= ' ' . $val['value'];
                }
            }
            return $search;
        });

```