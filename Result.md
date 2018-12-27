## \Leonied7\Yandex\Disk\Entity\Result
### Описание
`\Leonied7\Yandex\Disk\Entity\Result` - содержит информацию запроса к Яндекс.Диску (ответ, преобразованный результат)
> После выполнению любого запроса к Яндекс.Диску объект результат можно получить через объект `ResultList`, он содержит все результаты запросов к Яндекс.Диску
```php
/** @var \Leonied7\Yandex\Disk\Entity\Result $result */
$result = \Leonied7\Yandex\Disk\Collection\ResultList::getInstance()->getLast();
$result = $yandexDisk->getLastResult();
```
### Методы
* `isSuccess(void):bool` - Проверка успешности запроса 
* `getResponse(void):\Leonied7\Yandex\Disk\Curl\Response` - Возвращает ответ
* `getResponseCode(void):string` - код ответа от Яндекс.Диска
* `getResponseType(void):string` - формат ответа от Яндекс.Диска
* `getResult(void):mixed` - результат пропущеный через заранее установленный декоратор через `setDecorator`
* `getActualResult(void):mixed` - результат ответа от Яндекс.Диска
* `setDecorator(\Leonied7\Yandex\Disk\Model\Decorator)` - установка декоратора
* `getDecorator(void):\Leonied7\Yandex\Disk\Model\Decorator` - получение установленного декоратора [\Leonied7\Yandex\Disk\Model\Decorator](https://github.com/leonied7/yandex-disk-api/wiki/Decorator-Model)
* `getDecorateResult(\Leonied7\Yandex\Disk\Model\Decorator):mixed` - разовое декорирование результата через переданный декоратор
