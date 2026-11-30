# [Основные структуры данных в pandas](https://pandas.pydata.org/docs/user_guide/10min.html#basic-data-structures-in-pandas)

```python
import numpy as np
import pandas as pd
```

1. `Series`: одномерный массив с метками, содержащий данные любого типа, такие как целые числа, строки, объекты Python и т. д.
2. `DataFrame`: двумерная структура данных, которая хранит информацию в виде двумерного массива или таблицы со строками и столбцами.

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/052e604b-602f-4eb0-9f66-5d631c011d33" />


## [Series](https://pandas.pydata.org/docs/user_guide/dsintro.html?utm_source=chatgpt.com)

 это одномерный маркированный массив, способный хранить данные любого типа (целые числа, строки, числа с плавающей точкой, объекты Python и т. д.). Метки осей в совокупности называются индексом (index). Базовый метод создания Series заключается в вызове:
```python
s = pd.Series(data, index=index)
```
Здесь `data` может представлять собой множество разных вещей:
* словарь Python (dict)
* массив ndarray
* скалярное значение (например, 5)

Передаваемый `index` — это список меток осей. Поведение конструктора зависит от типа `data`:

**1. Из ndarray**

Если data является ndarray, длина `index` должна совпадать с длиной `data`. Если `index` не передан, он будет создан со значениями `[0, ..., len(data) - 1]`.
```python
s = pd.Series(np.random.randn(5), index=["a", "b", "c", "d", "e"])

s
# a    0.469112
# b   -0.282863
# c   -1.509059
# d   -1.135632
# e    1.212112
# dtype: float64

s.index
# Index(['a', 'b', 'c', 'd', 'e'], dtype='str')

pd.Series(np.random.randn(5))
# 0   -0.173215
# 1    0.119209
# 2   -1.044236
# 3   -0.861849
# 4   -2.104569
# dtype: float64
```
*Примечание: pandas поддерживает неуникальные значения индексов. При попытке выполнить операцию, не поддерживающую дублирующиеся значения индекса, в этот момент будет вызвано исключение.*

**2. Из словаря (dict)**
```python
d = {"b": 1, "a": 0, "c": 2}

pd.Series(d)
# b    1
# a    0
# c    2
# dtype: int64
```
Если передан `index`, из `data` будут извлечены значения, соответствующие меткам в индексе.
```python
d = {"a": 0.0, "b": 1.0, "c": 2.0}
pd.Series(d)
# a    0.0
# b    1.0
# c    2.0
# dtype: float64

pd.Series(d, index=["b", "c", "d", "a"])
# b    1.0
# c    2.0
# d    NaN
# a    0.0
# dtype: float64
```
*Примечание: NaN (not a number — «не число») — это стандартный маркер отсутствующих данных, используемый в pandas.*

**3. Из скалярного значения**

Если `data` является скалярным значением, оно будет повторено, чтобы соответствовать длине `index`. Если индекс не указан, по умолчанию используется `RangeIndex(1)`.
```python
pd.Series(5.0, index=["a", "b", "c", "d", "e"])
# a    5.0
# b    5.0
# c    5.0
# d    5.0
# e    5.0
# dtype: float64
```
### Поведение как ndarray и dict

Срезы и фильтрация сохраняют индекс; обращение по ключу работает как в словаре, а `get()` безопасно возвращает значение по умолчанию:
```python
s.iloc[:3]
# a    0.469112
# b   -0.282863
# c   -1.509059
# dtype: float64

s[s > s.median()]
# a    0.469112
# e    1.212112
# dtype: float64

s["e"] = 12.0
s.get("f", np.nan)
# nan
```
Для доступа к базовому массиву используют `s.array` (`ExtensionArray`) или `s.to_numpy()` (строго `numpy.ndarray`).

* Срезы и фильтрация сохраняют индекс; обращение по несуществующей метке через `s["f"]` вызывает `KeyError`, а `s.get("f")` возвращает `None` или значение по умолчанию.

* Кроме базовых типов `NumPy`, `dtype` может быть расширенным (`ExtensionDtype`, например `Categorical` или целочисленные типы с поддержкой пропусков).

* `s.array` возвращает `ExtensionArray` (удобно, когда нужно обойти автоматическое выравнивание), а `s.to_numpy()` — строго `numpy.ndarray`.

* Операции между `Series` и вызовы универсальных функций (`ufunc`) `NumPy` автоматически выравнивают данные по объединению индексов; при сочетании `Series` и `Index` приоритет остаётся за `Series`.

* У `Series` есть имя (`name`), которое можно задать или изменить через `rename()` (возвращает новый объект).

### Выравнивание и атрибут `name`

Операции между `Series` автоматически выравнивают данные по меткам и берут объединение индексов (несовпадающие метки дают `NaN`):
```python
s.iloc[1:] + s.iloc[:-1]
# a         NaN
# b   -0.565727
# c   -3.018117
# d   -2.271265
# e         NaN
# dtype: float64
```
У `Series` есть имя (`name`), которое можно задать или изменить через `rename()`:
```python
s = pd.Series(np.random.randn(5), name="something")
s2 = s.rename("different")
s2.name
# 'different'
```
## DataFrame

1. **Из словаря `Series`** (индексы объединяются, переданный `index` ограничивает строки, `columns` задаёт столбцы):
```python
d = {
    "one": pd.Series([1.0, 2.0, 3.0], index=["a", "b", "c"]),
    "two": pd.Series([1.0, 2.0, 3.0, 4.0], index=["a", "b", "c", "d"]),
}
df = pd.DataFrame(d)
df
#    one  two
# a  1.0  1.0
# b  2.0  2.0
# c  3.0  3.0
# d  NaN  4.0

pd.DataFrame(d, index=["d", "b", "a"], columns=["two", "three"])
#    two three
# d  4.0   NaN
# b  2.0   NaN
# a  1.0   NaN
```
2. **Из словаря списков/массивов или списка словарей:**
```python
data2 = [{"a": 1, "b": 2}, {"a": 5, "b": 10, "c": 20}]
pd.DataFrame(data2)
#    a   b     c
# 0  1   2   NaN
# 1  5  10  20.0
```
Также поддерживаются структурированные массивы, словари кортежей (создают `MultiIndex`), `Series`, списки `namedtuple` и `dataclass`, а также конструкторы `DataFrame.from_dict()` и `DataFrame.from_records()`.

### Работа со столбцами и цепочки методов

Добавление, изменение и удаление столбцов работают как в словаре; `insert()` ставит столбец на нужную позицию:
```python
df["three"] = df["one"] * df["two"]
df["flag"] = df["one"] > 2
del df["two"]
three = df.pop("three")
df.insert(1, "bar", df["one"])
df
#    one  bar   flag
# a  1.0  1.0  False
# b  2.0  2.0  False
# c  3.0  3.0   True
# d  NaN  NaN  False
```

Метод `assign()` возвращает новый `DataFrame` и сохраняет порядок аргументов, позволяя ссылаться на только что созданные столбцы:
```python
dfa = pd.DataFrame({"A": [1, 2, 3], "B": [4, 5, 6]})
dfa.assign(C=lambda x: x["A"] + x["B"], D=lambda x: x["A"] + x["C"])
#    A  B  C   D
# 0  1  4  5   6
# 1  2  5  7   9
# 2  3  6  9  12
```
Для выбора и вычисления столбцов в цепочках удобно использовать `select()`:
```python
dfa.select("A", C=pd.col("A") + pd.col("B"), D=pd.col("C") * 2)
#    A  C   D
# 0  1  5  10
# 1  2  7  14
# 2  3  9  18
```

# Индексация, выравнивание и NumPy
* df[col] — столбец (Series)
* df.loc[label] — строка по метке (Series)
* df.iloc[loc] — строка по позиции (Series)
* df[5:10] / df[bool_vec] — срез или булева фильтрация (DataFrame)
```python
df.loc["b"]
# one      2.0
# bar      2.0
# flag   False
# Name: b, dtype: object

df.iloc[2]
# one     3.0
# bar     3.0
# flag   True
# Name: c, dtype: object
```
При операциях между `DataFrame` выравнивание идёт по строкам и столбцам (объединение меток); при операции `DataFrame` и `Series` индекс `Series` выравнивается по столбцам `DataFrame` построчно:
```python
df = pd.DataFrame(np.random.randn(10, 4), columns=["A", "B", "C", "D"])
df2 = pd.DataFrame(np.random.randn(7, 3), columns=["A", "B", "C"])
(df + df2).isna().sum()
# A    3
# B    3
# C    3
# D    10
# dtype: int64
```
Транспонирование выполняется через `.T` или `.transpose()`. Большинство функций `NumPy` работают напрямую с `Series` и `DataFrame` с автоматическим выравниванием меток; крупные таблицы при выводе в консоль сокращаются, а для краткой сводки используется `info()`.





