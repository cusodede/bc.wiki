0. В PHP должен быть включён модуль `php_pgsq`.
1. Ставим, дефолтная админская учётка - `postgres/postgres`.
2. PHPStorm => Database => + => Data Source => PostgreSQL. Там всё, как всегда.
3. Создаём **_неймспейс_** (это как БД, только неймспейс), допустим, **bc**. Чтобы таблицы появились в списке, надо включить из меню отображение схемы public. Схема объектов не такая, как у MySQL, но разобраться можно.
4. db.conf:
```php
return [
	'class' => 'yii\db\Connection',
	'dsn' => 'pgsql:host=localhost;dbname=bc',
	'username' => 'postgres',
	'password' => 'postgres',
	'charset' => 'utf8',

	// Schema cache options (for production environment)
	'enableSchemaCache' => true,
	'schemaCacheDuration' => 60,
	'schemaCache' => 'cache',
];
```
4. Миграции не пройдут.
```
*** applying m180930_093408_sys_users
    > create table sys_users ...Exception: SQLSTATE[42804]: Datatype mismatch: 7 ОШИБКА:  столбец "deleted" имеет тип boolean, но тип выражения по умолчанию integer
HINT:  Перепишите выражение или преобразуйте его тип.
```
т.е. для движка 0 !== false. Фикс: `$this->boolean()->defaultValue(false)`.

```
*** applying m180930_093408_sys_users
    > create table sys_users ... done (time: 0.013s)
    > create index username on sys_users (username) ... done (time: 0.004s)
    > create unique index login on sys_users (login) ... done (time: 0.004s)
    > create unique index email on sys_users (email) ... done (time: 0.004s)
    > create index daddy on sys_users (daddy) ...Exception: SQLSTATE[42P07]: Duplicate table: 7 ОШИБКА:  отношение "daddy" уже существует
```
В PostgreSQL индексы должны иметь уникальное имя в пределах **всего неймспейса**. Фикс: добавить к именам индексов префикс из имени таблицы. Скорее всего, это дерьмо собачье, и DBA знают, как это правильно разруливать, но мы не DBA.

5. `yii service/init` не сработает. В PostgreSQL нет AUTO_INCREMENT. Там нужно выполнять что-то вроде
```sql
ALTER SEQUENCE id RESTART WITH 0
```
Делать это мы, конечно же не будем, а просто забьём на сброс инкремента: операция используется только единожды при инициализации приложения (тогда там и так будут нули), либо при разработке (а там пофиг).

Вставка дефолтного пользователя тоже не сработает. В PosgreSQL не `CURRENT_DATE()` а `CURRENT_DATE`, и нет приведения типов, т.е. 0 не превратится в false при вставке в deleted.

Исправляем, завелося.

# Дальнейшие приключения.

По мере использования обнаруживаем, что pgsql отличается от mysql примерно как ресторанная котлета от столовской.
* вроде то же самое, но диалект другой. Некоторые выражения и функции называются иначе, имеют другой синтаксис, или отсутствуют вовсе. **Решение**: по максимуму использовать ORM, и не использовать RAW SQL вообще; пусть фреймворк думает за вас. Но поможет не всегда.
* нет выражения `on update CURRENT_TIMESTAMP`. **Решается** [созданием функции, и подвешиванием её на триггер](https://stackoverflow.com/questions/1035980/update-timestamp-when-row-is-updated-in-postgresql).
* blob-поля отдаются не как string, а как stream. Про работу с потоками расписывать не буду, любой пятиклассник это должен понимать. **Решаем** как-то так:
```php
if (is_resource($value) && 'stream' === get_resource_type($value)) {
	$result = stream_get_contents($value);
	fseek($value, 0);//не забываем перемотать кассету
} else {
	$result = $value;
}
```

* типы строгие-престрогие, как мамка после родительского собрания. Нельзя пихнуть (string)"10500" в числовое поле, и ждать, что БД преобразует значение в число само. Даже ORM тут не поможет, только внимательность и покрытие тестами.
* зато есть полноценный bool, который не tinyInt. Нраица.
* null - это всегда null. Нельзя, например, пихнуть null в качестве default value в таблицу, и ждать, что движок поставит дефолтное значение. Надо писать волшебное слово **DEFAULT**.
* Автоинкремента полей тоже нет. Но так, как без автоинкремента вместо таблиц получаются конкременты (ставь лойс, если понял шутку без гугла), то в pgsql стыдливо запилили костыль **[SERIAL](https://postgrespro.ru/docs/postgresql/9.6/datatype-numeric#datatype-serial)**. `primaryKey()` в миграциях сгенерирует такой автоинкремент хорошо, но пихать туда null и ожидать появления следующего значения нельзя - см. предыдущий пункт, надо пихать или **DEFAULT**, или ничего.

# Mysql ON UPDATE

В postgres нет конструкции, подобной MySQL "CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP".
Для реализации подобного функционала необходимо создать триггерную функцию, которая будет обновлять необходимое поле нужными данными, и создать триггер, который при обновлении строки конкретной таблицы, будет дергать триггерную функцию.

Функция:
```sql
$this->execute("CREATE OR REPLACE FUNCTION update_updated_at_column() RETURNS TRIGGER AS $$ BEGIN NEW.updated_at = now(); RETURN NEW; END; $$ language 'plpgsql'");
```

Триггер:
```sql
$this->execute("CREATE TRIGGER update_updated_at  BEFORE UPDATE ON {$tableName} FOR EACH ROW EXECUTE PROCEDURE update_updated_at_column()");
```

# add column ... after ...

По причине того, что в postgres логическая модель данных прибита к физической, добавить поле не в конец, а в нужное место нет возможности, в нитернетах предлагают сделать новую табличку, и сделать insert from select, далее удалить табличку и переименовать новую

инфа в основном получена тут https://stackoverflow.com/questions/1243547/how-to-add-a-new-column-in-a-table-after-the-2nd-or-3rd-column-in-the-table-usin

Возможно на самом деле не совсем так, можно попробовать углубиться в "проблему".