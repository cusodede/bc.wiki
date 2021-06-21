[Модуль справочников](https://github.com/pozitronik/yii2-references) решает проблему добавления в сервис любых выносных key-value - хранилищ и работы с ними. Самый простой пример: добавление выбиралки типа данных в модель; сама запись модели должна хранить только type_id, а вся информация о самом типе хранится в справочнике.

Справочник не ограничивается только хранением ключ/значение, к ключу можно привязывать любые наборы данных. При этом модуль предоставляет средства управления имеющимися справочниками, в т.ч., редакторы для базовых случаев.

Этот мануал не является полной документацией модуля, скорее он описывает его возможности и приёмы работы с ним.

# Инсталляция
`composer require pozitronik/yii2-references "dev-master"`

# Конфигурация
Добавляем в конфиг в modules:

```php
'references' => [
	'class' => ReferencesModule::class,
	'defaultRoute' => 'references',
	'params' => [
		'baseDir' => [
			'@app/models/',
		]
	]
]
```

baseDir нужен для того, чтобы CRUD, встроенный в модуль, знал, откуда брать модели. Пути в параметре можно перечислять, модели в них ищутся рекурсивно (для оптимизации лучше сразу указывать конечные каталоги).

# Использование
## Для случаев, когда надо хранить справочник в таблице
1. Создаём таблицу, наследуясь от миграции pozitronik\references\models\ReferenceMigration

```php
/**
* Class m210528_155418_RefRegions
*/
class m210528_155418_RefRegions extends ReferenceMigration {
	public string $table_name = "ref_regions";
}
```
либо по классике.
Хороший тон - называть табличку с префиксом 'ref_';

Создаём, где надо, модель под этот справочник:

```php
/**
 * Class RefRegions
 */
class RefRegions extends Reference {

	public string $menuCaption = "Справочник регионов";
	public $moduleId = "Регионы";

	/**
	 * {@inheritdoc}
	 */
	public static function tableName():string {
		return 'ref_regions';
	}
}
```

В модели, которая будет использовать этот справочник, делаем свойство, и прописываем ему геттер:

```php

/**
 * This is the model class for table "stores".
 * ...
 * @property int $region Регион
 * ...
 * @property RefRegions $refRegions Регионы (справочник)
 */
class StoresAR extends ActiveRecord {
	/*......*/
	/**
	 * @return ActiveQuery
	 */
	public function getRefRegions():ActiveQuery {
		return $this->hasOne(RefRegions::class, ['id' => 'region']);
	}

}
```
Свойство называем с префиксом 'ref', чтобы легче считывалось.

Сеттер не рассматриваем, в модели мы храним только ключ, и предполагается, что меняется только он. При необходимости сеттер можно прописать аналогично сеттеру любой другой связанной модели.

Использование в поисковой модели - через `joinWith`.

Редактирование - `ReferenceSelectWidget` и `RefDepDrop` (но можно использовать любые другие виджеты, работая со справочником, как с ActiveRecord).

Отображение и фильтрация:
```php
[
	'attribute' => 'regionName',
	'format' => 'raw',
	'value' => static function(StoresSearch $model):string {
		return BadgeWidget::widget([
			'items' => $model->refRegions,
			'subItem' => 'name'
		]);
	},
	'filter' => Select2::widget([
		'model' => $searchModel,
		'attribute' => 'region',
		'data' => RefRegions::mapData(),
		'pluginOptions' => [
			'allowClear' => true,
			'placeholder' => ''
		]
	])
]
```

## Для случаев, когда справочник задаётся в коде

Это нужно для захардкоженных данных, например, для удобного перечисления (а-ля Enum), или при прототипировании (сначала захардкодили, поигрались, превратили в справочник сменой модели). Такие справочники, понятное дело, предназначены только для чтения.

Наследуемся от ArrayReference, конфиг справочника задаём в модели массивом:

```php
/**
 * Class RewardsOperationsConfig
 */
class RewardsOperationsConfig extends ArrayReference {
	public string $menuCaption = 'Конфигурация операций вознаграждений';

	public const OPERATION_SELL = 1;
	public const ACHIEVEMENT = 2;

	public array $items = [
		self::OPERATION_SELL => [
			'name' => 'Продажа товара'
		],
		self::ACHIEVEMENT => [
			'name' => 'Выполнение задания'
		]
	];

}
```

Свойство модели и геттер:
```php
/**
 * Class Rewards
 * ...
 * @property-read null|RewardsOperationsConfig $relatedOperations Конфигурация статусов операций
 */
class Rewards extends RewardsAR {

	/**
	 * @return null|RewardsOperationsConfig
	 * @throws Throwable
	 */
	public function getRelatedOperations():?RewardsOperationsConfig {
		return RewardsOperationsConfig::getRecord($this->operation);
	}
}
```

Подключение в поисковой модели пока прорабатывается, если столкнулись и вам надо - [вот решение](https://github.com/cusodede/dpl/blob/d2bafbcf7131327dd54fccb114d214c1c27f4291/models/reward/RewardsSearch.php#L71), предполагаю, что потом унифицируется.

Использование в шаблонах - аналогично предыдущему, всё должно работать.

# CRUD

В модуле уже есть CRUD, позволяющий смотреть/редактировать подключённые в конфиге справочники. Входная точка - references/references.

# Расширение атрибутов справочника

[CustomisableReference](https://github.com/pozitronik/yii2-references/blob/master/src/models/CustomisableReference.php) - пример, как расширить базовую модель, и привинтить к ней свой редактор.