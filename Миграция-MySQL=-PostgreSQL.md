0. В PHP должен быть включён модуль `php_pgsq`.
1. Ставим, дефолтная админская учётка - `postgres/postgres`.
2. PHPStorm => Database => + => Data Source => PostgreSQL. Там всё, как всегда.
3. Создаём БД (допустим, **bc**), чтобы появилось в списке, надо включить вид из меню. Схема объектов не такая, как у MySQL (индексы живут, как отдельные сущности), но разобраться можно.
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

