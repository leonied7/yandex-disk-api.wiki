## \Yandex\Disk\Model\Result
### Описание
`\Yandex\Disk\Model\Result` - содержит информацию запроса к Яндекс.Диску (ответ, преобразованный результат)
> После выполнению любого запроса к Яндекс.Диску объект результат можно получить через метод `getLastResult`
```php
/** @var \Yandex\Disk\Model\Result $result */
$result = $yandexDisk->getLastResult();
```
### Методы
* `isSuccess(void):bool` - Проверка успешности запроса 
* `getResponse(void):\Yandex\Disk\Curl\Response` - Возвращает ответ [\Yandex\Disk\Curl\Response](#curlResponse)
* `getResponseCode(void):string` - код ответа от Яндекс.Диска
* `getResponseType(void):string` - тип ответа от Яндекс.Диска
* `getResult(void):mixed` - результат ответа от Яндекс.Диска
* `getConvertedResult(void):mixed` - результат пропущеный через заранее установленный декоратор через `setDecorator`
* `setDecorator(\Yandex\Disk\Model\Decorator)` - установка декоратора
* `getDecorateResult(\Yandex\Disk\Model\Decorator):mixed` - декорированный результат через входной декоратор
