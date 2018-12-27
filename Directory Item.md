## \Leonied7\Yandex\Disk\Item\Directory
### Описание
Объект для работы с директорией на Яндекс.Диске

Чаще всего работа будет происходить следущим образом:
```php
use \Leonied7\Yandex\Disk;
$yandexDisk = new Disk('OAuth-токен');
/** @var Disk\Item\Directory $file */
$directory = $yandexDisk->directory('/path/to/directory');
// дальнейшая работа с директорией
```
### Методы
* `has([\Leonied7\Yandex\Disk\Collection\PropertyCollection $propertyCollection = null]):bool` - Проверка существования директории на Яндекс.Диске 
* `loadProperties(\Leonied7\Yandex\Disk\Collection\PropertyCollection $propertyCollection):\Leonied7\Yandex\Disk\Collection\PropertyCollection` - Запрашивает нужные свойства с Яндекс.Диска и возвращает коллекцию [\Leonied7\Yandex\Disk\Collection\PropertyCollection](https://github.com/leonied7/yandex-disk-api/wiki/Property-Collection)
* `getExistProperties(void):\Leonied7\Yandex\Disk\Collection\PropertyCollection` - Запрашивает все существующие свойства с Яндекс.Диска и возвращает коллекцию **Без значений!!!** [\Leonied7\Yandex\Disk\Collection\PropertyCollection](https://github.com/leonied7/yandex-disk-api/wiki/Property-Collection)
* `getProperties(void):\Leonied7\Yandex\Disk\Collection\PropertyCollection|null` - Возвращает ранее полученные свойства методами `has()` или `loadProperties()`
* `changeProperties(\Leonied7\Yandex\Disk\Collection\PropertyCollection $property):bool` - Изменяет переданные свойства на Яндекс.Диске 
* `saveProperties(void):bool` - Сохраняет изменнёную коллекцию свойств полученную из `loadProperties()`/`getProperties()` на Яндекс.Диске
* `move(string $destination[, $overwrite = true]):bool` - Перемещение/Переименование директории. Метод `getPath()` начнёт возвращать новый путь
* `copy(string $destination[, $overwrite = true]):bool` - Копирование директории
* `delete(void):bool` - Удаление директории
* `create(void):bool` - создаёт директорию на Яндекс.Диске
* `getChildren([\Leonied7\Yandex\Disk\Collection\PropertyCollection $propertyCollection = null[, int $offset = 0[, int $amount = null]]]):bool` - список вложенных элементов являющимися наследними *\Leonied7\Yandex\Disk\Item*
* `startPublish(void):boold` - начать публикацию директории
* `stopPublish(void):boold` - остановить публикацию директории
* `checkPublish(void):boold` - проверить публикацию директории
* `getPath(void):string` - путь текущей директории
* `isFile(void):bool` - является ли объект файлом
* `isDirectory(void):bool` - является ли объект директорией
* `getType(void):stirng` - возвращает file/directory в зависимости от типа элемента
* `getBuilder(void):\Leonied7\Yandex\Disk\Builder\Directory` - возвращает построитель запросов. Может быть использован для асинхронных запросов
