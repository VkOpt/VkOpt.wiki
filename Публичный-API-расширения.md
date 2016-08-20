VkOpt предоставляет публичный API для плагинов VkOpt и сторонних расширений.
Описанные объекты и методы API доступны на любой странице Вконтакте в контексте самой страницы.

## `window.vk_aj`

Объект с методами для работы с сетью через AJAX.

#### `vk_aj.get(url, callback)`

Используется для кросс-доменных запросов методом `GET`.

* `url` - полный адрес
* `callback` - функция, выполняемая после запроса. Должна принимать один параметр - тело ответа.

#### `vk_aj.post(url, paramsObj, callback)`

Используется для кросс-доменных запросов методом `POST`.

* `url` - полный адрес
* `paramsObj` - объект, содержащий дополнительные параметры запроса
* `callback` - функция, выполняемая после запроса. Должна принимать один параметр - тело ответа.

#### `vk_aj.head(url, callback)`

Используется для кросс-доменных запросов методом `HEAD` (возвращаются только заголовки ответа, без тела).

* `url` - полный адрес
* `callback` - функция, выполняемая после запроса. Должна принимать один параметр - объект (ключ-значение), содержащий заголовки ответа.

#### `vk_aj.ajax(options, callback)`

Используется для кросс-доменных запросов любым методом, самая гибкая функция. Может использоваться даже для скачивания файлов.

* `options` - объект, содержащий информацию о запросе:
    * `method` - строка, тип запроса, например 'get'
    * `url` - полный адрес, не должен быть пустым
    * `params` - объект с параметрами запроса
    * `headers` - объект с дополнительными заголовками запроса. Например, headers['Content-type']='text/html'
    * `data` - любой объект или массив с данными, который будет отправлен
    * `responseType` - формат ответа. По умолчанию 'text', но можно и 'arraybuffer' для скачивания файла. В этом случае файл вернется в виде Uint8Array. Все возможные значения [здесь](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest#xmlhttprequest-responsetype)

* `callback` - функция, выполняемая после запроса. Должна принимать один параметр - объект, который будет содержать:
    * `text` - текст ответа (то, что `responseText`)
    * `headers` - заголовки ответа (то, что `getAllResponseHeaders()`)
    * `status` - код статуса (то, что `status`)
    * `raw` - полностью всё тело ответа (то, что `response`)

## `window.dApi`

Обёртка вокруг [API Вконтакте](https://vk.com/dev/methods).

#### `dApi.call(method, inputParams, callback, captcha)`

Вызов метода API Вконтакте.

* `method` - название метода, например `'users.get'`
* `inputParams` - объект, содержащий параметры соответствующего метода API
* `callback`
    * либо функция `callback(response, response.response, response.error)`
    * либо объект с методом `ok(response, response.response, response.error)` и опционально с методом `error(response, response.error)`

* `captcha` - логическая переменная, указывающая, показывать ли окошко ввода капчи

## `window.Inj`

Объект с методами для изменения кода существующих функций.

#### `Inj.Start(func, inj_code)`

Вставляет новый код `inj_code` в начало функции `func`.

#### `Inj.End(func, inj_code)`

Вставляет новый код `inj_code` в конец функции `func`.

#### `Inj.Before(func, before_str, inj_code)`

Вставляет новый код `inj_code` в функцию `func` перед строкой `before_str`.

#### `Inj.After(func, after_str, inj_code)`

Вставляет новый код `inj_code` в функцию `func` после строки `after_str`.

#### `Inj.Replace(func, replace_str, inj_code)`

Вставляет новый код `inj_code` в функцию `func` вместо строки `replace_str`.



## Хранение больших кусков текста в скриптах (css, html-шаблоны)  
Т.к минимум правил синтаксиса применяется к блочным комментариям, то в них и храним css-код и шаблоны.  
Работает это так:  
1. создаём анонимную функцию, в которой блочный коммент имеет вид:  
```Javascript
/*field_name:

*/
```
2. Передаём эту функцию как аргумент в  

#### `vk_lib.get_block_comments(func)` 
и в результате получаем объект с полями в которых находится содержимое комментариев.  
  
Пример:  
```Javascript
var text_data = vk_lib.get_block_comments(function(){
  /*field_name1:
  Hell
  Word!
  */
  /*field_name2:
  Hello World!
1
2
3
  */
});
alert(text_data.field_name1);
alert(text_data.field_name2);
```

## Простая шаблонизация

#### `vk_lib.tpl_process(template, values);`  
template - шаблон, строка  
values - объект, поля для подстановки.  

Возвращает шаблон, в котором заменены все `{lng.ID_строки_из_ленга}` и `{vals.поле_из_values}`   
Пример:  
```Javascript
vk_lib.tpl_process('<a href="{vals.url}" class="{vals.css_class}">{lng.Links}</a>', {url:'http://vk.com', css_class:"test"}); // == "<a href="http://vk.com" class="test">Ссылки</a>"
```
