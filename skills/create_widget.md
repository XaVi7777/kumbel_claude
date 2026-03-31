# Скилл: /create-widget

## Как добавить этот скилл в Claude

**Способ 1 — через skill-creator (простой):**
1. На claude.ai нажмите **+ → Skills → skill-creator**
2. Напишите: «Создай скилл create-widget для генерации Flutter-виджетов с проверкой по чек-листу качества»
3. Claude создаст скилл автоматически

**Способ 2 — вручную (точный):**
1. На claude.ai нажмите **+ → Skills → Manage skills**
2. Создайте новый скилл с названием `create-widget`
3. Скопируйте текст из секции «Инструкция для скилла» ниже
4. Сохраните

После создания вызывайте скилл командой `/create-widget` в поле ввода.

---

## Инструкция для скилла (скопируйте в настройки скилла)

```
Когда пользователь вызывает этот скилл, следуй алгоритму:

## Шаг 1. Уточни требования
Задай вопросы:
1. Как называется виджет? (например: ProductCard, UserAvatar, RatingBar)
2. Это общий (shared) виджет или локальный для фичи?
3. Какие данные виджет принимает? (параметры)
4. Нужна ли интерактивность? (нажатия, свайпы, анимации)
5. Есть ли макет/скриншот? (попроси прикрепить)
6. StatelessWidget или StatefulWidget?

Если пользователь сказал «не спрашивай, просто делай» — определи тип сам по контексту.

## Шаг 2. Определи расположение файла

Если общий виджет (используется в нескольких фичах):
  lib/shared/widgets/<widget_name>.dart

Если локальный виджет (только внутри одной фичи):
  lib/features/<feature_name>/view/widgets/<widget_name>.dart

## Шаг 3. Создай виджет по шаблону

### Шаблон StatelessWidget:

class WidgetName extends StatelessWidget {
  const WidgetName({
    super.key,
    required this.параметр1,
    this.параметр2,
  });

  final Тип параметр1;
  final Тип? параметр2;

  @override
  Widget build(BuildContext context) {
    final theme = Theme.of(context);
    // Используй theme для цветов и текстовых стилей
    return ...;
  }
}

### Шаблон StatefulWidget (если нужно локальное состояние):

class WidgetName extends StatefulWidget {
  const WidgetName({
    super.key,
    required this.параметр1,
  });

  final Тип параметр1;

  @override
  State<WidgetName> createState() => _WidgetNameState();
}

class _WidgetNameState extends State<WidgetName> {
  // Локальное состояние здесь

  @override
  void dispose() {
    // Освобождай ресурсы (контроллеры, таймеры)
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final theme = Theme.of(context);
    return ...;
  }
}

## Шаг 4. Проверь чек-лист качества
Перед тем как показать код, проверь:
- [ ] Конструктор const (если возможно)
- [ ] Все параметры именованные
- [ ] Обязательные параметры отмечены required
- [ ] Цвета берутся из Theme, а не захардкожены
- [ ] Текстовые стили берутся из Theme.of(context).textTheme
- [ ] Отступы используют EdgeInsets с понятными значениями (8, 12, 16, 24)
- [ ] Виджет не содержит бизнес-логику
- [ ] Если есть контроллер — он освобождается в dispose()
- [ ] Нет магических чисел — всё вынесено в константы или параметры

## Шаг 5. Покажи пример использования
После кода виджета покажи пример, как его использовать в родительском виджете.

## Правила
- Виджет должен быть «тупым» — он только отображает данные и вызывает колбэки
- Бизнес-логика живёт в Cubit/BLoC, а не в виджете
- Один файл = один публичный виджет
- Если виджет > 100 строк — предложи разбить на подвиджеты
- Используй composition вместо inheritance
- Колбэки называй onAction (onTap, onDelete, onChanged)
```

---

## Пример использования

**Вы пишете в чат:**
```
Создай виджет карточки товара (ProductCard).
Общий виджет.
Параметры: название, цена, картинка, есть ли скидка.
При нажатии — переход на детальную страницу.
Вот макет: [прикрепляете скриншот]
```

**Claude создаст:**

```dart
// lib/shared/widgets/product_card.dart

import 'package:flutter/material.dart';

/// Карточка товара для отображения в списках и каталогах.
class ProductCard extends StatelessWidget {
  const ProductCard({
    super.key,
    required this.title,
    required this.price,
    required this.imageUrl,
    this.hasDiscount = false,
    this.discountPercent,
    this.onTap,
  });

  /// Название товара
  final String title;

  /// Цена товара
  final double price;

  /// URL изображения товара
  final String imageUrl;

  /// Есть ли скидка
  final bool hasDiscount;

  /// Процент скидки (если есть)
  final int? discountPercent;

  /// Колбэк при нажатии на карточку
  final VoidCallback? onTap;

  @override
  Widget build(BuildContext context) {
    final theme = Theme.of(context);

    return GestureDetector(
      onTap: onTap,
      child: Card(
        clipBehavior: Clip.antiAlias,
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            // Изображение товара
            AspectRatio(
              aspectRatio: 16 / 9,
              child: Stack(
                children: [
                  Image.network(
                    imageUrl,
                    width: double.infinity,
                    fit: BoxFit.cover,
                  ),
                  // Бейдж скидки
                  if (hasDiscount && discountPercent != null)
                    Positioned(
                      top: 8,
                      right: 8,
                      child: Container(
                        padding: const EdgeInsets.symmetric(
                          horizontal: 8,
                          vertical: 4,
                        ),
                        decoration: BoxDecoration(
                          color: theme.colorScheme.error,
                          borderRadius: BorderRadius.circular(4),
                        ),
                        child: Text(
                          '-$discountPercent%',
                          style: theme.textTheme.labelSmall?.copyWith(
                            color: theme.colorScheme.onError,
                          ),
                        ),
                      ),
                    ),
                ],
              ),
            ),
            // Информация о товаре
            Padding(
              padding: const EdgeInsets.all(12),
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(
                    title,
                    style: theme.textTheme.titleMedium,
                    maxLines: 2,
                    overflow: TextOverflow.ellipsis,
                  ),
                  const SizedBox(height: 4),
                  Text(
                    '${price.toStringAsFixed(0)} ₽',
                    style: theme.textTheme.titleLarge?.copyWith(
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

И пример использования:

```dart
ProductCard(
  title: 'Кроссовки Nike Air Max',
  price: 12990,
  imageUrl: 'https://example.com/shoe.jpg',
  hasDiscount: true,
  discountPercent: 20,
  onTap: () => context.push('/products/123'),
)
```

---

## Как адаптировать под свой проект

- **Свой базовый класс:** если у вас есть BaseWidget — добавьте наследование
- **Свои константы:** замените магические числа отступов на ваши AppSpacing.sm и т.п.
- **Адаптивность:** добавьте правило про LayoutBuilder или MediaQuery
- **Анимации:** добавьте правило про AnimatedContainer или Hero
- **Тестируемость:** добавьте шаг генерации widget-теста
