![](/images/homework1.png)
## Задание 1

**Условие:**
$$(X > 1) \land \overline{(X < 5) \lor (X < 3)} \text{ при } X = 2$$

**Решение:**
1. Подставим $X = 2$ в простые высказывания:
   - $A = (2 > 1)$ — **Истина**
   - $B = (2 < 5)$ — **Истина**
   - $C = (2 < 3)$ — **Истина**
2. Вычислим выражение:
   $$1 \land \overline{1 \lor 1} = 1 \land \overline{1} = 1 \land 0 = 0$$

**Ответ:** Высказывание **ложно**

---

## Задание 2

**Условие:**
«На улице пасмурная погода тогда и только тогда, когда не светит солнце».

**Решение:**
составляющие:
- $A$ — «На улице пасмурная погода».
- $B$ — «светит солнце».

Логическая связка «тогда и только тогда, когда» это эквивалентность ($\leftrightarrow$), а частица «не» — отрицанию ($\neg$ или черте сверху)


---

## Задание 3

**Условие:**
$$\overline{(\overline{X} \lor Y)} \leftrightarrow (Z \lor \overline{X} \lor Y)$$

**Решение:**

| $X$ | $Y$ | $Z$ | $\overline{X}$ | $\overline{X} \lor Y$ | $\overline{(\overline{X} \lor Y)}$ | $Z \lor \overline{X} \lor Y$ | Итог ($\leftrightarrow$) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 | 1 | 0 | 1 | **0** |
| 0 | 0 | 1 | 1 | 1 | 0 | 1 | **0** |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | **0** |
| 0 | 1 | 1 | 1 | 1 | 0 | 1 | **0** |
| 1 | 0 | 0 | 0 | 0 | 1 | 0 | **0** |
| 1 | 0 | 1 | 0 | 0 | 1 | 1 | **1** |
| 1 | 1 | 0 | 0 | 1 | 0 | 1 | **0** |
| 1 | 1 | 1 | 0 | 1 | 0 | 1 | **0** |

---

## Задание 4

**Уловие:**
$$(\overline{B} \lor \overline{A}) \land \overline{(\overline{A} \lor \overline{B})}$$

**решение:**
1. Применим закон де моргана ко второй скобке:
   $$\overline{(\overline{A} \lor \overline{B})} = \overline{\overline{A}} \land \overline{\overline{B}} = A \land B$$
2. Первая скобка по закону де моргана:
   $$\overline{B} \lor \overline{A} = \overline{A \land B}$$
3. Получаем:
   $$\overline{A \land B} \land (A \land B)$$
4. Обозначим $P = A \land B$. Тогда выражение имеет вид $\overline{P} \land P = 0$ (закон противоречия).

**Ответ:** 0 (тождественно ложное выражение)

---

## Задание 5

**Условие:**
$$((\overline{X} \land Y) \land (Y \leftrightarrow \overline{X})) \lor \overline{X}$$

**Решение:**
заменим эквивалентность $Y \leftrightarrow \overline{X}$ по правилу $A \leftrightarrow B = (A \land B) \lor (\overline{A} \land \overline{B})$:
$$Y \leftrightarrow \overline{X} = (Y \land \overline{X}) \lor (\overline{Y} \land X)$$

подставим в исходную формулу:
$$((\overline{X} \land Y) \land ((Y \land \overline{X}) \lor (\overline{Y} \land X))) \lor \overline{X}$$

---
