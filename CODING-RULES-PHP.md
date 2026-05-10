# 🐘 ТИПІЗАЦІЯ ТА STRICT_TYPES У PHP / WORDPRESS

> Цей файл — спеціалізовані правила для строгої типізації PHP коду в WordPress-темі. Винесено з `CODING-RULES-WORDPRESS.md` для зменшення розміру. Усі загальні WPCS-правила залишаються у `CODING-RULES-WORDPRESS.md`.

## 📑 ЗМІСТ

- [Загальна інформація](#загальна-інформація)
- [1. Правильна декларація `strict_types`](#1-правильна-декларація-strict_types)
- [2. Типізація функцій та методів (PHP 8.1+)](#2-типізація-функцій-та-методів-php-81)
- [3. Типізація властивостей класу (PHP 8.2+)](#3-типізація-властивостей-класу-php-82)
- [4. Nullable типи та Union Types (PHP 8.0+)](#4-nullable-типи-та-union-types-php-80)
- [5. Value Objects та Constructor Property Promotion](#5-value-objects-та-constructor-property-promotion-php-80)
- [6. Return Type для WordPress функцій](#6-return-type-для-wordpress-функцій)
- [7. Практичні приклади для KPL Theme](#7-практичні-приклади-для-kpl-theme)
- [8. Interface Design та PHPStan Compliance](#8-interface-design-та-phpstan-compliance)
- [9. Сучасні фічі PHP 8.2–8.4](#9-сучасні-фічі-php-82-84)

## Загальна інформація

> **Цільова версія проєкту: PHP 8.4** (підтримується з WordPress 6.7+, сумісність підтверджена для WP 6.9).

Використання строгої типізації (`declare(strict_types=1)`) та сучасної системи типів PHP підвищує:

- ✅ Стабільність коду.
- ✅ Зменшення silent failures (тихих помилок).
- ✅ Покращення підтримки IDE (автодоповнення, перевірки).
- ✅ Самодокументованість коду.
- ✅ Якість статичного аналізу (PHPStan level 8–9).

## 1. Правильна декларація `strict_types`

**КРИТИЧНО:** Директива `declare(strict_types=1);` має бути **найпершою** інструкцією у файлі, одразу після `<?php`.

```php
<?php
declare(strict_types=1);

/**
 * Файл з строгою типізацією.
 *
 * @package Project\Theme
 */

namespace Project\Theme\Core;

// БЕЗ strict_types: PHP конвертує "10" (string) → 10 (int) автоматично
// З declare(strict_types=1): викине TypeError, допоможе знайти помилку
```

**ВАЖЛИВО:**

- Діє **ЛИШЕ на той файл**, у якому оголошена.
- Має бути у **КОЖНОМУ** файлі окремо.
- Не поширюється на підключені файли.

## 2. Типізація функцій та методів (PHP 8.1+)

**Правило:** Завжди вказуйте типи аргументів та return type. Використовуйте `never` для функцій, що ніколи не повертають значення.

```php
<?php
declare(strict_types=1);

namespace Project\Theme\Utils;

/**
 * Отримує кількість переглядів посту з перевіркою типів.
 *
 * @param int $post_id ID посту (обов'язково integer).
 * @return int Кількість переглядів або 0.
 */
function get_post_views(int $post_id): int
{
	// get_post_meta може повернути mixed, тому приводимо тип
	$views = get_post_meta($post_id, 'post_views_count', true);

	if (!is_numeric($views)) {
		return 0;
	}

	return (int) $views;
}

/**
 * Термінує виконання з повідомленням про помилку.
 * never = функція НЕ ПОВЕРТАЄ — або throw, або exit/die.
 *
 * @param string $message
 * @return never
 */
function abort(string $message): never
{
	wp_die(esc_html($message), '', ['response' => 500]);
}

// ✅ ПРАВИЛЬНО
$views = get_post_views(125);

// ❌ ПОМИЛКА: Fatal Error: Argument #1 must be of type int
$views = get_post_views('125');
```

## 3. Типізація властивостей класу (PHP 8.2+)

**Typed Properties** — властивості класу з явним типом. З PHP 8.2 **`readonly` class** автоматично робить всі властивості immutable — використовуйте для DTO/Value Objects.

> ⚠️ **PHP 8.2+**: Динамічні властивості (без оголошення) є `deprecated` і кидають помилку у `readonly` класах. Завжди оголошуйте властивості явно.

```php
<?php
declare(strict_types=1);

namespace Project\Theme\SEO;

// ✅ PHP 8.2+: readonly class — всі властивості автоматично readonly
readonly class Seo_Config
{
	/**
	 * PHP 8.2: readonly class з constructor promotion.
	 */
	public function __construct(
		public string $title,
		public string $description = '',
		public bool   $is_indexable = true,
	) {}
}

// Старіший підхід (PHP 8.1) — лишається коректним, але 8.2 readonly class чистіший
class Metadata_Handler
{
	// Типізовані властивості
	private int    $post_id;
	private string $default_title;
	private bool   $is_indexable;

	public function __construct(
		int    $post_id,
		string $default_title = '',
		bool   $is_indexable = true
	) {
		$this->post_id       = $post_id;
		$this->default_title = $default_title;
		$this->is_indexable  = $is_indexable;
	}

	public function get_seo_title(): string
	{
		$custom_title = get_post_meta(
			$this->post_id,
			'_project_seo_title',
			true
		);

		return is_string($custom_title) && !empty($custom_title)
			? $custom_title
			: $this->default_title;
	}
}
```

### Типізовані константи класу (PHP 8.3+)

```php
<?php
declare(strict_types=1);

namespace Project\Theme\Blog;

class Reading_Time_Calculator
{
	// ✅ PHP 8.3: типізовані константи — тип гарантується для підкласів
	private const int    WORDS_PER_MINUTE_SLOW    = 150;
	private const int    WORDS_PER_MINUTE_AVERAGE = 200;
	private const int    WORDS_PER_MINUTE_FAST    = 250;
	public  const string VERSION                  = '1.0.0';
}
```

## 4. Nullable типи та Union Types (PHP 8.0+)

WordPress часто повертає `false` або `null` у випадку помилки. Використовуйте `?` (nullable) або union types.

> ⚠️ **PHP 8.4 DEPRECATED**: `function f(string $x = null)` — неявний nullable **є deprecated** в PHP 8.4.
> Завжди використовуйте явний `?string` або `string|null`.

**Nullable type (`?string`) — правильно:**

```php
<?php
declare(strict_types=1);

use WP_Post;

/**
 * Отримує заголовок посту або null.
 *
 * @param int $post_id
 * @return string|null
 */
function get_safe_post_title(int $post_id): ?string
{
	$post = get_post($post_id);

	if (!$post instanceof WP_Post) {
		return null;
	}

	return $post->post_title;
}

// Використання
$title = get_safe_post_title(123);
if (null !== $title) {
	echo esc_html($title);
}
```

**❌ ЗАБОРОНЕНО (PHP 8.4 deprecated):**

```php
// НЕ ПИСАТИ: неявний nullable — deprecated в PHP 8.4
function process(string $value = null): void {}

// ✅ ПРАВИЛЬНО: явний nullable
function process(?string $value = null): void {}
// або
function process(string|null $value = null): void {}
```

**Union Types (PHP 8.0+):**

```php
<?php
declare(strict_types=1);

/**
 * Отримує значення опції.
 *
 * @param string $key
 * @return string|int|bool|null Різні типи в залежності від опції
 */
function get_theme_option(string $key): string|int|bool|null
{
	$value = get_option("project_{$key}");

	if (false === $value) {
		return null;
	}

	return $value;
}
```

**Intersection Types (PHP 8.1+) — для складних контрактів:**

```php
<?php
declare(strict_types=1);

use Countable;
use Iterator;

// Приймає лише об'єкти, що реалізують обидва інтерфейси
function process_collection(Countable&Iterator $collection): void
{
	foreach ($collection as $item) {
		// ...
	}
}
```

## 5. Value Objects та Constructor Property Promotion (PHP 8.0+)

Замість асоціативних масивів (де структура не гарантована) використовуйте **DTO (Data Transfer Objects)** або **Value Objects**. З PHP 8.2 надавайте перевагу `readonly class`.

```php
<?php
declare(strict_types=1);

namespace Project\Theme\Blocks;

/**
 * Value Object для налаштувань кнопки.
 * PHP 8.2: readonly class — всі поля immutable, без повторення readonly на кожному.
 */
readonly class Button_Config
{
	/**
	 * @param string $text          Текст кнопки
	 * @param string $url           URL посилання
	 * @param string $style         Стиль (primary, secondary, tertiary)
	 * @param bool   $open_new_tab  Відкривати в новій вкладці
	 */
	public function __construct(
		public string $text,
		public string $url,
		public string $style        = 'primary',
		public bool   $open_new_tab = false,
	) {}
}

/**
 * Рендер кнопки з типізованою конфігурацією.
 *
 * @param Button_Config $config
 * @return void
 */
function render_button(Button_Config $config): void
{
	// ⚠️ БЕЗПЕКА: target="_blank" завжди з rel="noopener noreferrer"
	$target_attr = $config->open_new_tab
		? 'target="_blank" rel="noopener noreferrer"'
		: '';

	printf(
		'<a href="%s" class="btn btn-%s" %s>%s</a>',
		esc_url($config->url),
		esc_attr($config->style),
		$target_attr,
		esc_html($config->text)
	);
}

// Використання з named arguments (PHP 8.0+)
$btn = new Button_Config(
	text:  'Детальніше',
	url:   'https://example.com',
	style: 'outline'
);

render_button($btn);
```

**Переваги Value Objects:**

- ✅ IDE підказує доступні властивості.
- ✅ Неможливо передати невірну структуру.
- ✅ Самодокументованість коду.
- ✅ Перевірка типів на етапі розробки.

## 6. Return Type для WordPress функцій

WordPress функції часто повертають `mixed`. Додайте обгортки з типізацією:

```php
<?php
declare(strict_types=1);

/**
 * Обгортка get_option з гарантованим string.
 *
 * @param string $option
 * @param string $default
 * @return string
 */
function get_string_option(string $option, string $default = ''): string
{
	$value = get_option($option, $default);
	return is_string($value) ? $value : $default;
}

/**
 * Обгортка get_post_meta з гарантованим int.
 *
 * @param int    $post_id
 * @param string $key
 * @param int    $default
 * @return int
 */
function get_int_meta(int $post_id, string $key, int $default = 0): int
{
	$value = get_post_meta($post_id, $key, true);
	return is_numeric($value) ? (int) $value : $default;
}
```

## 7. Практичні приклади для KPL Theme

### Приклад 1: Blog Module з типізацією

> ⚠️ **ВИПРАВЛЕНО**: `str_word_count()` не є multibyte-safe для кирилиці/unicode.
> Використовуйте `preg_match_all` з `\p{L}` (PCRE unicode) — безпечно для будь-якого алфавіту.

```php
<?php
declare(strict_types=1);

namespace Project\Theme\Blog;

class Reading_Time_Calculator
{
	// ✅ PHP 8.3: типізовані константи
	private const int WORDS_PER_MINUTE_SLOW    = 150;
	private const int WORDS_PER_MINUTE_AVERAGE = 200;
	private const int WORDS_PER_MINUTE_FAST    = 250;

	public function __construct(
		private readonly int $words_per_minute = self::WORDS_PER_MINUTE_AVERAGE
	) {}

	/**
	 * Обчислює час читання.
	 * Використовує unicode-safe підрахунок слів (замість str_word_count).
	 *
	 * @param string $content Контент статті
	 * @return int Хвилини читання
	 */
	public function calculate(string $content): int
	{
		$text       = wp_strip_all_tags($content);
		// ✅ Unicode-safe: рахує послідовності літер будь-якого алфавіту
		$word_count = preg_match_all('/\p{L}+/u', $text, $matches);
		$minutes    = (int) ceil(($word_count ?: 0) / $this->words_per_minute);

		return max(1, $minutes);
	}

	/**
	 * Форматує час читання для виводу.
	 *
	 * @param int $minutes
	 * @return string
	 */
	public function format(int $minutes): string
	{
		return sprintf(
			_n(
				'%d хвилина читання',
				'%d хвилини читання',
				$minutes,
				'adv'
			),
			$minutes
		);
	}
}

// Використання
$calculator = new Reading_Time_Calculator(words_per_minute: 180);
$minutes    = $calculator->calculate(get_the_content() ?? '');
echo esc_html($calculator->format($minutes));
```

### Приклад 2: Category Icon Mapper з Backed Enum (PHP 8.1+)

> ⚠️ **ОНОВЛЕНО**: Замість `ICONS` map у класі — використовуйте `BackedEnum`.
> Enum є типобезпечним і унеможливлює передачу невалідного slug.

```php
<?php
declare(strict_types=1);

namespace Project\Theme\Blog;

/**
 * ✅ PHP 8.1: Backed Enum замість простого array-mapper.
 * Переваги: типобезпечність, IDE autocomplete, неможливо передати невалідне значення.
 */
enum Category_Icon: string
{
	case Cases       = 'кейси';
	case Tips        = 'поради';
	case Smm         = 'smm';
	case Advertising = 'реклама';
	case Technology  = 'технології';

	/**
	 * Повертає emoji-іконку для категорії.
	 */
	public function icon(): string
	{
		return match ($this) {
			self::Cases       => '📊',
			self::Tips        => '💡',
			self::Smm         => '📱',
			self::Advertising => '📈',
			self::Technology  => '💻',
		};
	}

	/**
	 * Безпечно отримує іконку за slug; повертає default якщо не знайдено.
	 *
	 * @param string $slug
	 * @param string $default
	 * @return string
	 */
	public static function icon_for_slug(string $slug, string $default = '📁'): string
	{
		$case = self::tryFrom($slug);
		return $case?->icon() ?? $default;
	}
}

// Використання
echo Category_Icon::icon_for_slug('smm');            // 📱
echo Category_Icon::icon_for_slug('невідоме', '🔖'); // 🔖
echo Category_Icon::Tips->icon();                     // 💡
```

**ВАЖЛИВО:**

- Ці методики роблять код самодокументованим.
- Значно покращують надійність у великих проєктах.
- IDE краще підказує та перевіряє код.
- Помилки виявляються на етапі розробки, а не production.

## 8. Interface Design та PHPStan Compliance

**КРИТИЧНО:** При створенні інтерфейсів та abstract класів дотримуйтесь цих правил.

> **PHPStan версія у проєкті**: використовувати **PHPStan 2.x** (актуальна 2.1.x, підтримує PHP 8.4).
> Цільовий рівень: **level 8** (level 9 — для критичних модулів).

### 8.1 Інтерфейс має декларувати ВСІ публічні методи

```php
<?php
declare(strict_types=1);

namespace Project\Events;

// ❌ НЕПРАВИЛЬНО - метод є в AbstractEvent, але не в інтерфейсі
interface EventInterface
{
	public function getName(): string;
	public function getPayload(): array;
	// getEventId() ВІДСУТНІЙ - PHPStan помилка!
}

// ✅ ПРАВИЛЬНО - всі методи оголошені в інтерфейсі
interface EventInterface
{
	public function getName(): string;
	public function getPayload(): array;
	public function getEventId(): ?int;        // ← Додано!
	public function setEventId(int $id): void; // ← Додано!
}

abstract class AbstractEvent implements EventInterface
{
	protected ?int $eventId = null;

	public function getEventId(): ?int
	{
		return $this->eventId;
	}

	public function setEventId(int $id): void
	{
		$this->eventId = $id;
	}
}
```

### 8.2 Правило «Interface First»

**При додаванні нового методу:**

1. **СПОЧАТКУ** додай метод до інтерфейсу.
2. **ПОТІМ** реалізуй в abstract/concrete класі.
3. **НІКОЛИ** не додавай методи лише до реалізації.

```php
// Порядок дій при додаванні нового методу:
// 1. EventInterface.php  → додати сигнатуру
// 2. AbstractEvent.php   → додати реалізацію
// 3. composer phpstan    → перевірити
```

### 8.3 PHPStan перевірка ПЕРЕД комітом

```bash
# ОБОВ'ЯЗКОВО перед кожним комітом:
composer phpstan

# Якщо є помилки типу "Call to an undefined method":
# → Перевір чи метод оголошений в інтерфейсі
# → Додай сигнатуру методу до інтерфейсу
```

**Типові PHPStan помилки та їх вирішення:**

| Помилка                                              | Причина                 | Вирішення                            |
| ---------------------------------------------------- | ----------------------- | ------------------------------------ |
| `Call to undefined method Interface::method()`       | Метод не в інтерфейсі   | Додати сигнатуру до інтерфейсу       |
| `Method must be compatible with Interface::method()` | Невірні типи параметрів | Виправити типи в реалізації          |
| `Return type must be compatible`                     | Невірний return type    | Синхронізувати типи                  |
| `Parameter #N implicitly nullable`                   | PHP 8.4 deprecated      | Замінити `T $x = null` → `?T $x`    |
| `Call to method on mixed`                            | Level 9 mixed-strict    | Додати guard `instanceof` або assert |

## 9. Сучасні фічі PHP 8.2–8.4

> Цей розділ описує фічі, доступні на цільовій версії **PHP 8.4**, та рекомендації щодо їх використання у проєкті.

### 9.1 Property Hooks (PHP 8.4)

Property Hooks дозволяють замінити більшість getter/setter методів inline-логікою прямо у властивості класу. Зменшують boilerplate на 60–70%.

```php
<?php
declare(strict_types=1);

namespace Project\Theme\Core;

class Post_Meta_Model
{
	// ✅ PHP 8.4: set-hook валідує значення при присвоєнні
	public string $slug {
		set(string $value) {
			if (empty(trim($value))) {
				throw new \InvalidArgumentException('Slug не може бути порожнім');
			}
			$this->slug = sanitize_title($value);
		}
	}

	// get-hook обчислює значення динамічно
	public string $permalink {
		get => get_permalink($this->post_id) ?: '';
	}

	public function __construct(
		public readonly int $post_id,
	) {}
}

// Використання
$model       = new Post_Meta_Model(post_id: 42);
$model->slug = ' My Post Title! '; // автоматично → 'my-post-title'
echo $model->permalink;             // динамічний get
```

> ⚠️ **Коли НЕ використовувати Property Hooks**: якщо логіка get/set складна (>5 рядків), або потрібен доступ до зовнішніх сервісів — лишайте окремі методи.

### 9.2 Asymmetric Visibility (PHP 8.4)

Дозволяє задати різну видимість для читання та запису властивості.

```php
<?php
declare(strict_types=1);

namespace Project\Theme\Core;

class Theme_Config
{
	// public read, private write — без readonly (можна змінювати всередині класу)
	public private(set) string $version    = '1.0.0';
	public protected(set) int  $post_count = 0;

	public function increment(): void
	{
		$this->post_count++; // ✅ дозволено всередині класу
	}
}

$config = new Theme_Config();
echo $config->version;      // ✅ public read
// $config->version = '2';  // ❌ Error: Cannot modify private(set) property
```

### 9.3 DNF Types (PHP 8.2)

Disjunctive Normal Form — комбінація Intersection та Union типів.

```php
<?php
declare(strict_types=1);

use Countable;
use Iterator;
use Stringable;

// (Countable&Iterator)|Stringable — або колекція, або рядковий об'єкт
function process_data((Countable&Iterator)|Stringable $data): string
{
	if ($data instanceof Stringable) {
		return (string) $data;
	}

	return implode(', ', iterator_to_array($data));
}
```

### 9.4 Fibers (PHP 8.1) — для асинхронних задач

```php
<?php
declare(strict_types=1);

namespace Project\Theme\Async;

// Fiber для довготривалих задач (наприклад, batch processing)
$fiber = new \Fiber(function(): void {
	$value = \Fiber::suspend('first');
	echo "Отримали: {$value}\n";
});

$first = $fiber->start();    // → 'first'
$fiber->resume('hello');     // → 'Отримали: hello'
```

---

**Last Updated:** 2026-05-10
**PHP Target:** 8.4 | **PHPStan:** 2.x (level 8+) | **WordPress:** 6.7+
