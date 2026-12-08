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

## Pandas.read_csv

Читает `CSV-файл` (или другой текстовый файл с разделителями) в `DataFrame` либо возвращает итератор `TextFileReader` при указании `chunksize / iterator`. Поддерживает пути (`str`, `os.PathLike`), файлоподобные объекты (`StringIO`, открытые файлы) и `URL` (`http`, `ftp`, `s3`, `gs`, `file` и др. — для некоторых схем нужны доп. библиотеки вроде `s3fs`).
```python
import pandas as pd

df = pd.read_csv("data.csv")
#    Name  Value
# 0   foo      1
# 1   bar      2
# 2  #baz      3
```

### Основные параметры

**Разделители, заголовки и выбор столбцов/строк**
* `sep` / `delimiter` — разделитель (по умолчанию ','). `sep=None` определяет разделитель через `csv.Sniffer` (включает `python-движок`). Строка длиннее 1 символа (кроме `'\s+'`) трактуется как регулярное выражение.

* `header` — номер строки (или список номеров для `MultiIndex`) под имена столбцов (по умолчанию `'infer': 0` без `names`, иначе `None`). `header=None` — без строки заголовка; пустые имена становятся `Unnamed: i`, дубликаты получают суффикс `.1`, `.2` и т. д.

* `names` — список имён столбцов (если в файле уже есть заголовок и его нужно заменить, передайте `header=0`).

* `index_col` — столбец (или список для `MultiIndex`) под индекс строк; `index_col=False` запрещает использовать первый столбец как индекс.

* `usecols` — подмножество столбцов (список имён/позиций или функция-фильтр). Порядок элементов списка не меняет порядок столбцов в `DataFrame`.

* `nrows` — число строк данных для чтения (не считая заголовка и пропущенных строк).

* `skiprows` / `skipfooter` — сколько строк пропустить в начале (или по индексу/условию) и в конце (`skipfooter` не работает с `engine='c'`). skiprows - позволяет пропустить строки при чтении. `pd.read_csv("data.csv", skiprows=[1, 3])` -  Pandas пропустит строки с указанными позициями (нумерация начинается с нуля). Важно: при работе с заголовками нужно учитывать, что пропуск строк влияет на то, какая строка будет считаться заголовком.

skipfooter - позволяет пропустить определённое количество строк в конце файла.
`pd.read_csv("data.csv", skipfooter=2, engine="python")`. Почему здесь `engine="python"`? У Pandas есть разные движки чтения CSV. Движок c быстрее, но не поддерживает некоторые возможности, в частности skipfooter. Поэтому для этой задачи понадобится Python engine.

```python
pd.read_csv("data.csv", header=None)
#       0      1
# 0  Name  Value
# 1   foo      1
# 2   bar      2
# 3  #baz      3

pd.read_csv("data.csv", index_col="Value")
#         Name
# Value       
# 1        foo
# 2        bar
# 3       #baz
```

**Типы данных, пропуски и даты**
* `dtype` — тип для всего файла или словарь {столбец: тип}. Пропуски распознаются до приведения типа; `converters` применяется вместо `dtype` к сырому тексту.

* `na_values`, `keep_default_na`, `na_filter` — дополнительные маркеры пропусков (`NaN`), включение/отключение стандартного набора (`''`, `'NaN'`, `'N/A'`, `'NULL'` и др.) и отключение поиска пропусков для ускорения (`na_filter=False`).

* `thousands`, `decimal` — разделитель тысяч и десятичный разделитель (например, `decimal=','`).

* `parse_dates`, `date_format`, `dayfirst` — парсинг дат/времени (список столбцов, `True` для индекса; форматы вроде `"%d/%m/%Y"`, `"ISO8601"` или `"mixed"`). Без `parse_dates` даты читаются как `object`.
```python
pd.read_csv("data.csv", dtype={"Value": float})
#    Name  Value
# 0   foo    1.0
# 1   bar    2.0
# 2  #baz    3.0

pd.read_csv("data.csv", na_values=["foo", "bar"])
#    Name  Value
# 0   NaN      1
# 1   NaN      2
# 2  #baz      3

df = pd.read_csv(
    "tmp.csv",
    parse_dates=[1, 2],
    date_format={"col 2": "%d/%m/%Y", "col 3": "%a %d %b %Y"},
)
df.dtypes
# col 1             int64
# col 2    datetime64[ns]
# col 3    datetime64[ns]
# dtype: object
```
**Движки, большие файлы, кодировки и битые строки**
* `engine` — `'c'`, `'python'` или `'pyarrow'`. C и `pyarrow` быстрее, python поддерживает больше возможностей.

* `chunksize` / `iterator` — чтение частями (`TextFileReader`); `low_memory=True` (только C-движок) снижает потребление памяти, но может приводить к смешанным типам в столбце (`DtypeWarning`) — для надёжности ставят `low_memory=False` или задают `dtype`.

* `compression` — распаковка на лету (`'infer'`, `'gzip'`, `'zip'`, `'tar'`, `'zstd'` и др.; можно передать `dict`).

* `encoding`, `encoding_errors`, `comment`, `quotechar`, `quoting`, `on_bad_lines` (`'error'`, `'warn'`, `'skip'` или функция для строк с лишними полями), `storage_options`, `dtype_backend` (`'numpy_nullable'`, `'pyarrow'`).
```python
pd.read_csv("data.csv", comment="#")
#   Name  Value
# 0  foo      1
# 1  bar      2
```
**Важные нюансы**
* Имена столбцов из строки заголовка всегда становятся строками (`str`); для другого типа передайте names явно (с `header=0`, если заголовок есть в файле).

* Строки с комментариями (`comment`) и пустые строки (при `skip_blank_lines=True`) не учитываются при определении header, но учитываются в `skiprows`.

* Если при парсинге даты не удаётся привести к `datetime` (например, из-за странного формата или смешения часовых поясов), столбец остаётся `object` — в таких случаях лучше допарсить его через `pd.to_datetime()` после чтения.

## Pandas.DataFrame.rename

Переименовывает метки строк (`index`) или столбцов (`columns`). Для словарей и функций значения должны быть уникальными (отображение 1-к-1); метки, которых нет в словаре, остаются без изменений, а лишние ключи по умолчанию не вызывают ошибку (`errors='ignore'`).
```python
import pandas as pd

df = pd.DataFrame({"A": [1, 2, 3], "B": [4, 5, 6]})
df.rename(columns={"A": "a", "B": "c"})
#    a  c
# 0  1  4
# 1  2  5
# 2  3  6
```
**Основные параметры**
* `index` / `columns` — словарь или функция для переименования строк (`index`) или столбцов (`columns`). Рекомендуемый способ вызова.
* `mapper` и `axis` (`0` / `'index'` по умолчанию или `1` / `'columns'`) — альтернативный способ задать преобразование и целевую ось (`mapper + axis=0` эквивалентно `index=...`).
* `level` — номер или имя уровня для `MultiIndex`, если нужно переименовать метки только в одном уровне.
* `errors` ('ignore' по умолчанию или 'raise') — при 'raise' выбрасывает KeyError, если в словаре указана метка, отсутствующая на выбранной оси.
* `inplace` (False по умолчанию) — если True, изменяет DataFrame на месте и возвращает None (устаревает с 3.1.0, планируется к удалению в 4.0 по PDEP-8).
* `copy` — игнорируется с pandas 3.0.0 (работает `Copy-on-Write`, удалят в 4.0).

Переименование индексов строк, приведение типов меток и обработка ошибок:
```python
df.rename(index={0: "x", 1: "y", 2: "z"})
#    A  B
# x  1  4
# y  2  5
# z  3  6

df.rename(index=str).index
# Index(['0', '1', '2'], dtype='str')

df.rename(columns={"A": "a", "B": "b", "C": "c"}, errors="raise")
# KeyError: ['C'] not found in axis
```
Вызов через `mapper` и `axis` (в том числе с функцией):
```python
df.rename(str.lower, axis="columns")
#    a  b
# 0  1  4
# 1  2  5
# 2  3  6

df.rename({1: 2, 2: 4}, axis="index")
#    A  B
# 0  1  4
# 2  2  5
# 4  3  6
```
* Если нужно задать или изменить само имя оси (`index.name` / `columns.name`), а не её метки, используется `DataFrame.rename_axis()`.
* В словаре для `index` или `columns` можно указать только часть меток — остальные сохранят текущие значения.

## Pandas.DataFrame.to_csv

Записывает `DataFrame` в `CSV-файл` (или другой формат с разделителями). По умолчанию сохраняет индекс строк и заголовки столбцов. Если `path_or_buf=None`, возвращает `CSV` в виде строки (`str`), иначе записывает в путь/буфер и возвращает `None`.
```python
import pandas as pd

df = pd.DataFrame(
    [["Raphael", "red", "sai"], ["Donatello", "purple", "bo staff"]],
    columns=["name", "mask", "weapon"],
)
df.to_csv("out.csv", index=False)
```
### Основные параметры

**Путь, режим записи, заголовки и индекс**
* `path_or_buf` — путь (`str` или `os.PathLike`), объект с методом `write()` или `None` (возвращает строку). Для текстового файлового объекта рекомендуется открывать его с `newline=''`.
* `mode — 'w'` (перезаписать/очистить по умолчанию), `'x'` (создать новый файл, ошибка если уже существует) или `'a'` (дописать в конец).
* `columns` — список столбцов для записи.
* `header — True` по умолчанию; можно передать список строк как псевдонимы столбцов или `False`, чтобы не писать заголовки.
* `index` / `index_label` — записывать ли индекс строк (True по умолчанию) и какое имя дать столбцу/столбцам индекса (`index_label=False` отключает метку имени индекса, что удобно при импорте в R).
```python
df.to_csv(index=False)
# 'name,mask,weapon\nRaphael,red,sai\nDonatello,purple,bo staff\n'
```
**Форматирование значений и разделители**
* `sep` — разделитель полей (по умолчанию ',', строка длиной 1).
* `na_rep` — строка для пропущенных значений (по умолчанию '').
* `float_format` — формат чисел с плавающей точкой (строка формата вроде `'%.2f'` или вызываемый объект вроде `'{:.2e}'.format)`. Вызываемый объект имеет приоритет над прочим числовым форматированием, включая `decimal`. Если задан `float_format`, числа с плавающей точкой превращаются в строки, поэтому `csv.QUOTE_NONNUMERIC` посчитает их нечисловыми.
* `decimal` — десятичный разделитель (по умолчанию '.', для европейского формата часто ',').
* `date_format` — строка формата для объектов datetime.
* `quotechar`, `quoting`, `doublequote`, `escapechar`, `lineterminator` — управление кавычками, экранированием и переводом строк (по умолчанию `os.linesep`).
```python
df.to_csv("out1.csv", float_format="%.2f")
df.to_csv("out2.csv", float_format="{:.2e}".format)
```
**Сжатие, кодировка, объём и хранилища**
* `compression` — сжатие на лету (`'infer'` по расширению файла: `.gz`, `.bz2`, `.zip`, `.xz`, `.zst`, `.tar` и др.; `None` — без сжатия; либо `dict` с ключом `'method'` и дополнительными параметрами).
* `encoding` / `errors — кодировка (по умолчанию `'utf-8'`, не поддерживается для небинарного файлового объекта) и обработка ошибок кодирования.
* `chunksize` — число строк, записываемых за один раз.
* `storage_options` — параметры подключения для URL/облачных хранилищ (заголовки для `HTTP(S)`, настройки для `s3://`, `gcs://` и т. п. через `fsspec` / `urllib`).
```python
compression_opts = {"method": "zip", "archive_name": "out.csv"}
df.to_csv("out.zip", index=False, compression=compression_opts)
```
`to_csv()` не создаёт несуществующие папки автоматически — вложенные каталоги нужно создать заранее через `Path(...).parent.mkdir(parents=True, exist_ok=True)` или `os.makedirs(..., exist_ok=True)`.
```python
from pathlib import Path

filepath = Path("folder/subfolder/out.csv")
filepath.parent.mkdir(parents=True, exist_ok=True)
df.to_csv(filepath)
```

## Временные ряды и работа с датами в pandas 
```python
import datetime
import numpy as np
import pandas as pd
```
Концепция | Скалярный класс| Класс массива/индекса | Тип данных pandas | Основной способ создания
|--|--|--|--|--|
Момент времени (Date times) | Timestamp,DatetimeIndex | "datetime64[us] / datetime64[us, tz]"| "to_datetime, date_range"
Длительность (Time deltas) | Timedelta | TimedeltaIndex | timedelta64[us] | "to_timedelta, timedelta_range"
Интервал / период (Time spans) | Period,PeriodIndex | period[freq] | "Period, period_range"
Календарное смещение (Date offsets) | DateOffset | — | object (в Series) | DateOffset

* Разрешение по умолчанию — микросекунды (`'us'`), также поддерживаются `'s'`, `'ms'` и `'ns'`; переключение выполняется через `as_unit()`.
* Отсутствующее время обозначается как `pd.NaT` (работает как `np.nan: pd.NaT == pd.NaT` возвращает `False`).
* Время можно хранить как в индексе `Series/DataFrame` (стандартный подход для временных рядов), так и как обычный столбец данных.
```python
friday = pd.Timestamp("2018-01-05")
friday.day_name()
# 'Friday'

(friday + pd.Timedelta("1 day")).day_name()
# 'Saturday'

# Прибавить 1 рабочий день (пятница -> понедельник)
(friday + pd.offsets.BDay()).day_name()
# 'Monday'

pd.NaT == pd.NaT
# False
```
`Timestamp` **vs** `Period`
* `Timestamp` / `DatetimeIndex` — конкретные точки во времени.
* `Period` / `PeriodIndex` — регулярные интервалы времени с привязанной частотой (`'M'`, `'D'` и т. д.). Список `Timestamp` автоматически становится `DatetimeIndex`, список `Period` — `PeriodIndex`.
```python
pd.Timestamp("2012-05-01")
# Timestamp('2012-05-01 00:00:00')

pd.Period("2011-01")
# Period('2011-01', 'M')

ts = pd.Series(np.random.randn(3), [pd.Period("2012-01"), pd.Period("2012-02"), pd.Period("2012-03")])
ts.index
# PeriodIndex(['2012-01', '2012-02', '2012-03'], dtype='period[M]')
```

### Преобразование в даты (`to_datetime`)

* Для `Series` возвращает `Series`, для списка/массива — `DatetimeIndex`, для одной строки — `Timestamp`.
* `dayfirst=True` включает европейский формат «день-месяц-год», но не строго: если дата не парсится так, pandas разберёт её как `dayfirst=False` с предупреждением.
* `format` ускоряет парсинг и задаёт точный шаблон (`"%d-%m-%Y %H:%M"`).
* `errors='coerce'` заменяет нераспознанные строки на `NaT` вместо выброса `ValueError` (`errors='raise'` по умолчанию).
* Можно собрать дату из столбцов `DataFrame` с именами `year`, `month`, `day` (обязательные) и `hour`, `minute`, `second`, `millisecond`, `microsecond`, `nanosecond` (опциональные).
* Начиная с `pandas 3.0.0` строки парсятся в разрешение `'us'`, и только при наличии наносекунд в строке — в `'ns'`.
```python
pd.to_datetime(pd.Series(["Jul 31, 2009", "Jan 10, 2010", None]))
# 0   2009-07-31
# 1   2010-01-10
# 2          NaT
# dtype: datetime64[us]

pd.to_datetime(["04-01-2012 10:00"], dayfirst=True)
# DatetimeIndex(['2012-01-04 10:00:00'], dtype='datetime64[us]', freq=None)

pd.to_datetime("12-11-2010 00:00", format="%d-%m-%Y %H:%M")
# Timestamp('2010-11-12 00:00:00')

pd.to_datetime(["2009/07/31", "asd"], errors="coerce")
# DatetimeIndex(['2009-07-31', 'NaT'], dtype='datetime64[us]', freq=None)

df = pd.DataFrame({"year": [2015, 2016], "month": [2, 3], "day": [4, 5]})
pd.to_datetime(df)
# 0   2015-02-04
# 1   2016-03-05
# dtype: datetime64[us]
```
### Unix-время (Epoch) и `origin`
* При конвертации чисел через `to_datetime` по умолчанию используется `unit='ns'` и точка отсчёта `origin='unix'` (1970-01-01). Для других единиц укажите `unit='s'`, `'ms'` и т. д., а для другой начальной даты — `origin`.
* Числа `float` имеют точность около 15 значащих цифр, поэтому при переводе в высокие разрешения возможны погрешности округления — для точных меток лучше использовать int64.
* Передавать tz напрямую вместе с epoch нельзя (`ValueError`): сначала создайте наивную метку, затем вызовите `.tz_localize(...)`.
* Обратный перевод в Unix-секунды надёжнее всего делать через вычитание `pd.Timestamp`("1970-01-01") и целочисленное деление на `pd.Timedelta("1s")`, либо через `.as_unit("s").astype(np.int64)`.
```python
pd.to_datetime([1349720105, 1349806505], unit="s")
# DatetimeIndex(['2012-10-08 18:15:05', '2012-10-09 18:15:05'], dtype='datetime64[us]', freq=None)

pd.to_datetime([1, 2, 3], unit="D", origin=pd.Timestamp("1960-01-01"))
# DatetimeIndex(['1960-01-02', '1960-01-03', '1960-01-04'], dtype='datetime64[us]', freq=None)

stamps = pd.date_range("2012-10-08 18:15:05", periods=2, freq="D")
(stamps - pd.Timestamp("1970-01-01")) // pd.Timedelta("1s")
# Index([1349720105, 1349806505], dtype='int64')
```

### Генерация диапазонов, часовые пояса и ресемплинг
* `date_range()` (по умолчанию частота 'D' — календарные дни) и `bdate_range()` (по умолчанию `'B'` — рабочие дни) строят регулярные `DatetimeIndex` по комбинациям `start`, `end`, `periods` и `freq` (границы включительные).
* Для пользовательских рабочих графиков в `bdate_range()` используют `freq='C'` (или `'CBMS'`) вместе с параметрами `weekmask` и `holidays`.
* Часовые пояса: `tz_localize("UTC")` назначает пояс наивным датам, `tz_convert`("US/Pacific") переводит в другой пояс.
* Ресемплинг: `ts.resample("2h").mean()` агрегирует ряд на новую частоту.
```python
dti = pd.date_range("2018-01-01", periods=3, freq="h").tz_localize("UTC")
dti.tz_convert("US/Pacific")
# DatetimeIndex(['2017-12-31 16:00:00-08:00', '2017-12-31 17:00:00-08:00',
#                '2017-12-31 18:00:00-08:00'],
#               dtype='datetime64[us, US/Pacific]', freq='h')

idx = pd.date_range("2018-01-01", periods=5, freq="h")
ts = pd.Series(range(len(idx)), index=idx)
ts.resample("2h").mean()
# 2018-01-01 00:00:00    0.5
# 2018-01-01 02:00:00    2.5
# 2018-01-01 04:00:00    4.0
# Freq: 2h, dtype: float64

pd.bdate_range(
    "2011-01-01", "2011-01-15",
    freq="C", weekmask="Mon Wed Fri", holidays=[datetime.datetime(2011, 1, 5)]
)
# DatetimeIndex(['2011-01-03', '2011-01-07', '2011-01-10', '2011-01-12',
#                '2011-01-14'],
#               dtype='datetime64[us]', freq='C')
```
### Частичная строковая индексация (Partial string indexing)

Строки, распознаваемые как даты (включая сокращения до года '2011' или года-месяца '2011-6'), можно передавать для выборки и срезов. Поскольку это индексация по меткам, обе границы среза включаются, включая все временные отметки внутри конечного дня или месяца. Часовые пояса (UTC-смещения) также учитываются.

* Важно: выбор строк в `DataFrame` по одной строке даты через `df['2013']` больше не поддерживается — используйте `df.loc['2013']` (для срезов `df['2013-1':'2013-2'] работает`).
* Срез vs точное совпадение: если переданная строка грубее разрешения индекса (`index.resolution`), возвращается срез (`Series/DataFrame`); если точность совпадает или выше — конкретный элемент (скаляр/строка). Минимальное разрешение `DatetimeIndex` — `'day'`.
```python
ts["2011-6"]
# 2011-06-30    1.071804
# Freq: BME, dtype: float64

# Для DataFrame по одной метке даты — только через .loc
dft.loc["2013"]

# Срез включает весь последний день месяца до 23:59:00
dft["2013-1":"2013-2"]

# В MultiIndex используется .loc или pd.IndexSlice
dft2.loc["2013-01-05"]
dft2.loc[pd.IndexSlice[:, "2013-01-05"], :]
```
### Точная индексация, полуоткрытые интервалы, время суток и `truncate`

* Объекты `datetime` / `Timestamp` задают точное время (неуказанные часы/минуты считаются 00:00:00), срез по-прежнему включает обе границы.
* Невключающие срезы (например, t1<t<t2) строят через булеву маску или через index.get_slice_bound(..., side="right" / "left") в паре с `.iloc[lo:hi]` (быстрее на больших рядах).
* `at_time()` и `between_time()` выбирают записи по времени суток независимо от даты (у `between_time` параметр `inclusive` управляет включением границ: `'both'`, `'left'`, `'right'`, `'neither'`).
* `truncate(before=..., after=...)` обрезает ряд, подставляя нули в неуказанные компоненты даты (в отличие от строкового среза, который захватывает весь период). Сложная выборочная индексация `(iloc[[0, 2, 6]])` сохраняет `DatetimeIndex`, но сбрасывает `freq` в `None`
```python
# Невключающий срез на отсортированном индексе
lo = ts_example.index.get_slice_bound("2000-01-02", "right")
hi = ts_example.index.get_slice_bound("2000-01-04", "left")
ts_example.iloc[lo:hi]
# 2000-01-03    2
# Freq: D, dtype: int64

# Выборка по времени суток
ts_time.at_time("12:00")
ts_time.between_time("00:00", "12:00", inclusive="left")

# truncate трактует "2011-12" как 2011-12-01 00:00:00
ts2.truncate(before="2011-11", after="2011-12")
```
### Компоненты даты и времени

У `Timestamp`, `DatetimeIndex` и через аксессор `.dt` у `Series` доступны свойства:

* **Части даты/времени:** year, month, day, hour, minute, second, microsecond, nanosecond, date, time, timetz.
* **Календарные свойства:** dayofyear (day_of_year), dayofweek (day_of_week, weekday, где понедельник = 0, воскресенье = 6), quarter, days_in_month, is_leap_year.
* **Границы периодов:** is_month_start / is_month_end, is_quarter_start / is_quarter_end, is_year_start / is_year_end.
* **Неделя года (ISO 8601):** idx.isocalendar() или s.dt.isocalendar() (возвращает year, week, day).

### Объекты `DateOffset`

`DateOffset` задаёт относительный календарный сдвиг (в отличие от `Timedelta`, который прибавляет строго фиксированное число секунд — это заметно при переводе часов на летнее/зимнее время). Смещения от часа и меньше (`Hour`, `Minute`, `Second` и т. д.) ведут себя как `Timedelta`.

**Основные классы и строковые псевдонимы (`freq`)**

Класс DateOffset | Псевдоним | Описание
|--|--|--|
Day / BDay (BusinessDay) / CDay | 'D' / 'B' / 'C' | Календарный / рабочий / кастомный рабочий день
Week / WeekOfMonth / LastWeekOfMonth | 'W' / 'WOM' / 'LWOM' | Неделя / N-й день недели месяца
MonthEnd / MonthBegin | 'ME' / 'MS' | Конец / начало календарного месяца
BMonthEnd / BMonthBegin | 'BME' / 'BMS' | Конец / начало рабочего месяца
CBMonthEnd / CBMonthBegin | 'CBME' / 'CBMS' | Конец / начало кастомного рабочего месяца
SemiMonthEnd / SemiMonthBegin | 'SME' / 'SMS' | 15-е число и конец / начало месяца
QuarterEnd / QuarterBegin (BQuarter*) | 'QE' / 'QS' ('BQE' / 'BQS') | Конец / начало квартала (календарного / рабочего)
HalfYearEnd / HalfYearBegin (BHalfYear*) | 'HYE' / 'HYS' ('BHYE' / 'BHYS') | Конец / начало полугодия
YearEnd / YearBegin (BYear*) | 'YE' / 'YS' ('BYE' / 'BYS') | Конец / начало года
FY5253 / FY5253Quarter / Easter | 'RE' / 'REQ' / — | Розничный год/квартал (52–53 недели) / Пасха
BusinessHour / CustomBusinessHour | 'bh' / 'cbh' | Рабочий / кастомный рабочий час
Hour / Minute / Second / Milli / Micro / Nano | 'h' / 'min' / 's' / 'ms' / 'us' / 'ns' | Фиксированные единицы времени

### Методы и параметризация смещений

* `rollforward(ts)` и `rollback(ts)` сдвигают дату вперёд или назад к ближайшей допустимой точке смещения, если дата ещё не попадает на неё (проверить можно через `is_on_offset(ts))`. Прибавление/вычитание (`ts + offset`, `ts - offset`) сдвигает дату безусловно.
* `normalize()` (или параметр `normalize=True`) сбрасывает время до `00:00:00`.
* Смещения можно параметризовать (например, `Week(weekday=4)`, `YearEnd(month=6)`) и применять к `Series` и `DatetimeIndex целиком` (некоторые сложные смещения вроде BQuarterEnd не векторизованы и выдают PerformanceWarning).
```python
# Перевод часов (Европа/Хельсинки): Timedelta прибавляет 24 ч, DateOffset — 1 календарный день
ts = pd.Timestamp("2016-10-30 00:00:00", tz="Europe/Helsinki")
ts + pd.Timedelta(days=1)
# Timestamp('2016-10-30 23:00:00+0200', tz='Europe/Helsinki')
ts + pd.DateOffset(days=1)
# Timestamp('2016-10-31 00:00:00+0200', tz='Europe/Helsinki')

# Условный сдвиг (rollforward) vs безусловный (-)
ts_end = pd.Timestamp("2021-07-30")
offset = pd.offsets.BMonthEnd()
offset.rollforward(ts_end)
# Timestamp('2021-07-30 00:00:00')
ts_end - offset
# Timestamp('2021-06-30 00:00:00')

# Сброс времени на полночь
(pd.Timestamp("2014-01-01 09:00") + pd.offsets.Day()).normalize()
# Timestamp('2014-01-02 00:00:00')
```
### Кастомные рабочие дни и рабочие часы

* `CustomBusinessDay` (`CDay`, `'C'`) и `CustomBusinessMonthBegin/End` позволяют задать свои выходные через weekmask (например, "Sun Mon Tue Wed Thu") и список праздников через holidays или готовый календарь (USFederalHolidayCalendar).
* `BusinessHour` (`'bh'`) по умолчанию считает рабочим временем `09:00–17:00` с понедельника по пятницу; при выходе за конец дня остаток часов переносится на следующий рабочий день. Поддерживает ночные смены (`start="17:00"`, `end="09:00"`).
* `CustomBusinessHour` (`'cbh'`) объединяет логику `BusinessHour` и `CustomBusinessDay` (учитывает `weekmask`, `holidays` и `calendar`).
```python
from pandas.tseries.holiday import USFederalHolidayCalendar

bday_us = pd.offsets.CustomBusinessDay(calendar=USFederalHolidayCalendar())
datetime.datetime(2014, 1, 17) + bday_us
# Timestamp('2014-01-21 00:00:00')

bh = pd.offsets.BusinessHour()
pd.Timestamp("2014-08-01 16:30") + bh
# Timestamp('2014-08-04 09:30:00')

bhour_mon = pd.offsets.CustomBusinessHour(start="10:00", weekmask="Tue Wed Thu Fri")
datetime.datetime(2014, 1, 17, 15) + bhour_mon * 2
# Timestamp('2014-01-21 10:00:00')
```
# Псевдонимы смещений, календари праздников и методы временных рядов в pandas 

```python
import datetime
import numpy as np
import pandas as pd

```

---

## Псевдонимы смещений (Offset aliases) и периодов (Period aliases)

Строковые псевдонимы часто взаимозаменяемы с экземплярами `DateOffset` в функциях вроде `date_range()` и `bdate_range()`. Их можно комбинировать (например, `"2h20min"` или `"1D10us"`). Для нефиксированных календарных шагов вроде «ровно 1 год от произвольной даты» используют `pd.DateOffset(years=1)`.

### Основные псевдонимы смещений (Offset aliases)

| Псевдоним | Описание |
| --- | --- |
| `'B'` / `'C'` | Рабочий день / кастомный рабочий день |
| `'D'` | Календарный день |
| `'W'` | Еженедельно (по умолчанию окончание в воскресенье, т. е. `'W-SUN'`) |
| `'ME'` / `'SME'` / `'BME'` / `'CBME'` | Конец месяца / полумесяца (15-е и конец) / рабочий конец / кастомный рабочий конец |
| `'MS'` / `'SMS'` / `'BMS'` / `'CBMS'` | Начало месяца / полумесяца (1-е и 15-е) / рабочее начало / кастомное рабочее начало |
| `'QE'` / `'BQE'` / `'QS'` / `'BQS'` | Конец / начало квартала (обычного / рабочего) |
| `'YE'` / `'BYE'` / `'YS'` / `'BYS'` | Конец / начало года (обычного / рабочего) |
| `'h'` / `'bh'` / `'cbh'` | Час / рабочий час / кастомный рабочий час |
| `'min'` / `'s'` / `'ms'` / `'us'` / `'ns'` | Минута, секунда, миллисекунда, микросекунда, наносекунда |

### Псевдонимы периодов (Period aliases)

`'B'`, `'D'`, `'W'` (по умолчанию `'W-SUN'`), `'M'` (месячный), `'Q'` (квартальный), `'Y'` (годовой), `'h'`, `'min'`, `'s'`, `'ms'`, `'us'`, `'ns'`.

### Якорные смещения (Anchored offsets) и правила сдвига

Якорные псевдонимы позволяют задать день недели (`W-SUN` .. `W-SAT`) или месяц окончания/начала года для квартальных и годовых частот: `(B)QE-JAN` .. `(B)QE-DEC`, `(B)QS-JAN` .. `(B)QS-DEC`, `(B)YE-JAN` .. `(B)YE-DEC`, `(B)YS-JAN` .. `(B)YS-DEC`.

* В `date_range()` / `bdate_range()` возвращаются только метки внутри интервала `[start_date, end_date]`. Если `start_date` не попадает на частоту, старт сдвигается вперёд до следующей допустимой точки; если `end_date` — назад до предыдущей.
* **Правила сдвига для якорных смещений (`MonthBegin`, `MonthEnd`, `WeekEnd` и др.):**
* `n != 0`, дата **не** на якоре: сначала привязывается к следующему/предыдущему якорю, затем делает еще `|n| - 1` шагов вперед или назад.
* `n != 0`, дата **на** якоре: делает ровно `|n|` шагов вперед или назад.
* `n == 0`: на якоре остаётся на месте, вне якоря сдвигается вперёд до следующего якоря.



```python
# Старт 2020-01-06 не совпадает с началом месяца 'MS', поэтому первый элемент — 2020-02-01
pd.date_range("2020-01-06", "2020-04-03", freq="MS")
# DatetimeIndex(['2020-02-01', '2020-03-01', '2020-04-01'], dtype='datetime64[us]', freq='MS')

# Комбинированные смещения
pd.date_range("2011-01-01", periods=4, freq="2h20min")
# DatetimeIndex(['2011-01-01 00:00:00', '2011-01-01 02:20:00',
#                '2011-01-01 04:40:00', '2011-01-01 07:00:00'],
#               dtype='datetime64[us]', freq='140min')

# Якорное смещение при n=0 вне якоря
pd.Timestamp("2014-01-02") + pd.offsets.MonthBegin(n=0)
# Timestamp('2014-02-01 00:00:00')

```

---

## Праздники и календари праздников (`holiday`)

`AbstractHolidayCalendar` задаёт правила праздников (`Holiday`) и диапазон генерации (`start_date` и `end_date`, по умолчанию `1970-01-01` .. `2200-12-31`; при изменении на классе затрагивают все подклассы).

* **Правила переноса праздников с выходных (`observance`):** `next_workday`, `previous_workday`, `nearest_workday` (сб -> пт, вс -> пн), `before_nearest_workday`, `after_nearest_workday`, `sunday_to_monday`, `next_monday_or_tuesday`, `previous_friday`, `next_monday`, `weekend_to_monday`.
* `get_calendar("ИмяКласса")` возвращает экземпляр импортированного класса календаря, а `HolidayCalendarFactory` объединяет календари и правила.

```python
from pandas.tseries.holiday import (
    AbstractHolidayCalendar,
    Holiday,
    HolidayCalendarFactory,
    MO,
    USFederalHolidayCalendar,
    USLaborDay,
    USMemorialDay,
    get_calendar,
    nearest_workday,
)

class ExampleCalendar(AbstractHolidayCalendar):
    rules = [
        USMemorialDay,
        Holiday("July 4th", month=7, day=4, observance=nearest_workday),
        Holiday("Columbus Day", month=10, day=1, offset=pd.DateOffset(weekday=MO(2))),
    ]

cal = get_calendar("ExampleCalendar")
new_cal = HolidayCalendarFactory("NewExampleCalendar", cal, USLaborDay)
offset = pd.offsets.CustomBusinessDay(calendar=cal)
datetime.datetime(2012, 7, 3) + offset
# Timestamp('2012-07-05 00:00:00')

```

---

## Методы объектов для временных рядов

### Сдвиг (`shift`) и смена частоты (`asfreq`)

* `ts.shift(1)` (без `freq`) сдвигает значения относительно индекса, добавляя `NaN` в начале/конце.
* `ts.shift(5, freq="D")` (с `freq`) сдвигает сами метки в индексе без выравнивания значений и без появления лидирующих `NaN`.
* `ts.asfreq(freq, method=...)` переводит ряд на новую частоту (для `DatetimeIndex` — удобная обёртка над `reindex`), опционально заполняя пропуски (например, `method="pad"`). Перевод в нативные `datetime.datetime` — через `.to_pydatetime()`.

```python
rng = pd.date_range("2012-01-01", periods=3, freq="D")
ts = pd.Series([0, 1, 2], index=rng)
ts.shift(5, freq="D")
# 2012-01-06    0
# 2012-01-07    1
# 2012-01-08    2
# Freq: D, dtype: int64

dr = pd.date_range("1/1/2010", periods=3, freq=3 * pd.offsets.BDay())
s_b = pd.Series([1.0, 2.0, 3.0], index=dr)
s_b.asfreq(pd.offsets.BDay(), method="pad")
# 2010-01-01    1.0
# 2010-01-04    1.0
# 2010-01-05    1.0
# 2010-01-06    2.0
# 2010-01-07    2.0
# 2010-01-08    2.0
# 2010-01-11    3.0
# Freq: B, dtype: float64

```

### Ресемплинг (`resample`), агрегация и `origin`

`resample()` работает как группировка по времени с последующей агрегацией (`sum`, `mean`, `std`, `sem`, `max`, `min`, `median`, `first`, `last`, `ohlc`, `agg(...)`) либо итерацией по группам `(name, group)`. Для `DataFrame` можно указать столбец через `on=...` или уровень `MultiIndex` через `level=...`, а также управлять `axis`, `kind` (`'timestamp'` / `'period'`) и `convention` (`'start'` / `'end'`).

* **Границы интервалов (`closed` и `label`):** по умолчанию для большинства частот оба параметра равны `'left'`, а для `'ME'`, `'YE'`, `'QE'`, `'BME'`, `'BYE'`, `'BQE'` и `'W'` — `'right'`. Будьте внимательны с `'B'`: при `closed='left', label='left'` данные воскресенья могут попасть в пятницу; чтобы сдвинуть их на понедельник, используйте `closed='right', label='right'`.
* **Апсемплинг и разреженные ряды:** при переходе к более частым интервалам (`"250ms"`) пропуски заполняют через `.ffill()` (с параметром `limit=...`) или `.asfreq()`. На очень разреженных рядах `resample` создаёт много пустых корзин — чтобы считать только непустые группы, можно группировать через `groupby(...)` с функцией округления метки.
* **Начало корзин (`origin`):** по умолчанию `'start_day'` (начало дня первой точки). `'epoch'` фиксирует сетку относительно `1970-01-01` (результат на пересекающемся отрезке не зависит от точки старта ряда); также можно задать произвольный `Timestamp` или смещение `Timedelta`.

```python
rng = pd.date_range("1/1/2012", periods=100, freq="s")
ts_sec = pd.Series(np.arange(100), index=rng)
ts_sec.resample("5min").ohlc()
#             open  high  low  close
# 2012-01-01     0    99    0     99

# Апсемплинг с ограничением заполнения вперед
ts_sec[:2].resample("250ms").ffill(limit=2)
# 2012-01-01 00:00:00.000    0.0
# 2012-01-01 00:00:00.250    0.0
# 2012-01-01 00:00:00.500    0.0
# 2012-01-01 00:00:00.750    NaN
# 2012-01-01 00:00:01.000    1.0
# Freq: 250ms, dtype: float64

# Фиксация сетки интервалов по эпохе
ts_sec.resample("17min", origin="epoch").sum().head(2)
# 2011-12-31 23:52:00    0
# 2012-01-01 00:09:00    0
# Freq: 17min, dtype: int64

```
# Дополнение к ресемплингу, периоды (`Period`) и часовые пояса 

```python
import datetime
import dateutil
import numpy as np
import pandas as pd
from zoneinfo import ZoneInfo

```

---

## Сдвиг границ и обратный ресемплинг (`origin`, `offset`, `end`, `end_day`)

* Параметр `origin='start'` задаёт точкой отсчёта первую метку ряда, а `offset` добавляет смещение к точке отсчёта по умолчанию (`start_day`).
* Обратный ресемплинг фиксирует правую границу интервалов (`closed='right'` по умолчанию):
* `origin='end'` считает результат от `текущая метка - freq` до `текущая метка` включительно справа.
* `origin='end_day'` берёт за точку отсчёта верхнюю полночь максимальной метки (`rng.max().ceil('D')`) и выстраивает сетку назад с шагом `freq`.



```python
start, end = "2000-10-01 23:30:00", "2000-10-02 00:30:00"
rng = pd.date_range(start, end, freq="7min")
ts = pd.Series(np.arange(len(rng)) * 3, index=rng)

ts.resample("17min", origin="start").sum()
# 2000-10-01 23:30:00     9
# 2000-10-01 23:47:00    21
# 2000-10-02 00:04:00    54
# 2000-10-02 00:21:00    24
# Freq: 17min, dtype: int64

ts.resample("17min", origin="end").sum()
# 2000-10-01 23:35:00     0
# 2000-10-01 23:52:00    18
# 2000-10-02 00:09:00    27
# 2000-10-02 00:26:00    63
# Freq: 17min, dtype: int64

ts.resample("17min", origin="end_day").sum()
# 2000-10-01 23:38:00     3
# 2000-10-01 23:55:00    15
# 2000-10-02 00:12:00    45
# 2000-10-02 00:29:00    45
# Freq: 17min, dtype: int64

```

---

## Временные интервалы: `Period`, `PeriodIndex` и `period[freq]`

`Period` обозначает интервал времени заданной длительности (`freq` не может быть отрицательным, например `"-3D"` вызовет ошибку). Последовательность интервалов собирается в `PeriodIndex` через `pd.period_range()` или `pd.PeriodIndex()`.

* **Арифметика:** прибавление/вычитание целого числа сдвигает период на это число шагов его собственной частоты; операции между `Period` с разной частотой запрещены. Для частот от дня и мельче (`D`, `h`, `min`, `s`, `ms`, `us`, `ns`) допустимо сложение с совместимыми смещениями/дельтой, иначе — `IncompatibleFrequency` (`ValueError`). Разность двух `Period` одной частоты возвращает объект кратного смещения.
* **Тип `period[freq]` и конвертация:** `pi.astype("period[D]")` меняет частоту периода (аналог `.asfreq(how=...)` с режимами `'start'`/`'s'` и `'end'`/`'e'`). При переводе в «надпериод» (например, месяц в год `Y-NOV`) период относится к тому году, в который попадает его конец. Перевод между временными метками и периодами: `.to_period()` и `.to_timestamp(how=...)`.
* **Частичная строковая индексация:** работает на `PeriodIndex` аналогично `DatetimeIndex` (включая немонотонные индексы и включение обеих границ среза).
* **Даты вне лимитов `Timestamp`:** `PeriodIndex` и `Series` с `Period` позволяют работать с датами за пределами диапазона `Timestamp` (например, 1215–1381 гг. или 9999 год).

```python
p = pd.Period("2014-07-01 09:00", freq="h")
p + datetime.timedelta(minutes=120)
# Period('2014-07-01 11:00', 'h')

prng = pd.period_range("1/1/2011", "1/1/2012", freq="M")
ps = pd.Series(np.arange(len(prng)), prng)
ps["2011-10":"2011-12"]
# 2011-10     9
# 2011-11    10
# 2011-12    11
# Freq: M, dtype: int64

p_q = pd.Period("2012Q1", freq="Q-DEC")
p_q.asfreq("D", "e")
# Period('2012-03-31', 'D')

s_num = pd.Series([20121231, 20141130, 99991231])
span = pd.PeriodIndex(
    s_num.apply(lambda x: pd.Period(year=x // 10000, month=x // 100 % 100, day=x % 100, freq="D"))
)
span
# PeriodIndex(['2012-12-31', '2014-11-30', '9999-12-31'], dtype='period[D]')

```

---

## Часовые пояса, `fold` и переходы на летнее/зимнее время (DST)

* По умолчанию объекты `DatetimeIndex` и `Series` не привязаны к часовому поясу (`tz is None`, тип `datetime64[us]`); при наличии пояса тип имеет вид `datetime64[us, tz]`.
* Поддерживаются строки базы Olson (по умолчанию возвращают `zoneinfo.ZoneInfo`; префикс `dateutil/` — `dateutil`), а также объекты `ZoneInfo`, `dateutil.tz` (для UTC в `dateutil` используется `dateutil.tz.tzutc()`) и `datetime.timezone`.
* **Локализация и конвертация:** `tz_localize(tz)` задаёт пояс «наивным» меткам, `tz_convert(tz)` переводит уже привязанные к поясу метки в другой пояс. Внутри pandas хранит метки в UTC: значения с одинаковым моментом в UTC считаются равными даже в разных поясах, а операции между рядами в разных поясах выравниваются по UTC и возвращают результат в UTC.
* **Снятие пояса:** `tz_localize(None)` убирает пояс, оставляя локальное отображение времени; `tz_convert(None)` сначала переводит в UTC и затем убирает пояс.
* **Параметр `fold`:** при создании `Timestamp` или `datetime` из компонентов с `zoneinfo`/`dateutil` указывает, какое из двух одинаковых локальных времён при переводе часов назад имеется в виду: `fold=0` (первое) или `fold=1` (второе).
* **Неоднозначное время (`ambiguous`) при локализации** (перевод часов назад): `'raise'` (по умолчанию), `'infer'`, `'NaT'` или булев вектор (`True` — летнее время DST, `False` — стандартное).
* **Несуществующее время (`nonexistent`) при локализации** (перевод часов вперёд): `'raise'` (по умолчанию), `'NaT'`, `'shift_forward'`, `'shift_backward'` или объект `Timedelta`.

```python
rng_zi = pd.date_range("3/6/2012 00:00", periods=3, freq="D", tz="Europe/London")
rng_zi.tz_convert("US/Eastern")
# DatetimeIndex(['2012-03-05 19:00:00-05:00', '2012-03-06 19:00:00-05:00',
#                '2012-03-07 19:00:00-05:00'],
#               dtype='datetime64[us, US/Eastern]', freq=None)

pd.Timestamp(
    year=2019, month=10, day=27, hour=1, minute=30,
    tz="dateutil/Europe/London", fold=1,
)
# Timestamp('2019-10-27 01:30:00+0000', tz='dateutil//usr/share/zoneinfo/Europe/London')

rng_hourly = pd.DatetimeIndex(
    ["11/06/2011 00:00", "11/06/2011 01:00", "11/06/2011 01:00", "11/06/2011 02:00"]
)
rng_hourly.tz_localize("US/Eastern", ambiguous="infer")
# DatetimeIndex(['2011-11-06 00:00:00-04:00', '2011-11-06 01:00:00-04:00',
#                '2011-11-06 01:00:00-05:00', '2011-11-06 02:00:00-05:00'],
#               dtype='datetime64[us, US/Eastern]', freq=None)

dti_dst = pd.date_range(start="2015-03-29 02:30:00", periods=2, freq="h")
dti_dst.tz_localize("Europe/Warsaw", nonexistent="shift_forward")
# DatetimeIndex(['2015-03-29 03:00:00+02:00', '2015-03-29 03:30:00+02:00'],
#               dtype='datetime64[us, Europe/Warsaw]', freq=None)

```
# Часовые пояса в `Series` и `to_numpy()`

У `Series` с часовым поясом тип данных выглядит как `datetime64[us, tz]`. Управлять поясом можно через аксессор `.dt` (`dt.tz_localize()`, `dt.tz_convert()`) или через `.astype("datetime64[us, другой_пояс]")`.

```python
import pandas as pd

s_naive = pd.Series(pd.date_range("20130101", periods=3))
s_aware = pd.Series(pd.date_range("20130101", periods=3, tz="US/Eastern"))

s_naive.dt.tz_localize("UTC").dt.tz_convert("US/Eastern")
# 0   2012-12-31 19:00:00-05:00
# 1   2013-01-01 19:00:00-05:00
# 2   2013-01-02 19:00:00-05:00
# dtype: datetime64[us, US/Eastern]

s_aware.astype("datetime64[us, CET]")
# 0   2013-01-01 06:00:00+01:00
# 1   2013-01-02 06:00:00+01:00
# 2   2013-01-03 06:00:00+01:00
# dtype: datetime64[us, CET]

```

---

## Особенности `Series.to_numpy()` с часовыми поясами

NumPy не поддерживает часовые пояса на уровне `datetime64`, поэтому:

* Для **наивного** `Series` `to_numpy()` возвращает нативный массив `dtype='datetime64[us]'`.
* Для `Series` **с часовым поясом** `s_aware.to_numpy()` по умолчанию возвращает медленный массив объектов `dtype=object` из `Timestamp` (он тратит больше памяти и работает медленнее).
* `s_aware.to_numpy(dtype="datetime64[us]")` переводит значения в **UTC**, убирает пояс и возвращает нативный массив `datetime64[us]`.
* Явный `dtype=object` полезен, если нужно сохранить информацию о поясе для каждого элемента, например при обратной сборке в `Series`.

```python
s_aware.to_numpy()
# array([Timestamp('2013-01-01 00:00:00-0500', tz='US/Eastern'),
#        Timestamp('2013-01-02 00:00:00-0500', tz='US/Eastern'),
#        Timestamp('2013-01-03 00:00:00-0500', tz='US/Eastern')],
#       dtype=object)

s_aware.to_numpy(dtype="datetime64[us]")
# array(['2013-01-01T05:00:00.000000', '2013-01-02T05:00:00.000000',
#        '2013-01-03T05:00:00.000000'], dtype='datetime64[us]')

pd.Series(s_aware.to_numpy(dtype=object))
# 0   2013-01-01 00:00:00-05:00
# 1   2013-01-02 00:00:00-05:00
# 2   2013-01-03 00:00:00-05:00
# dtype: datetime64[us, US/Eastern]

```
# `pandas.to_datetime`

Преобразует скаляр, последовательность, `Series`, `DataFrame` или словареподобный объект в объекты даты/времени pandas (`Timestamp`, `DatetimeIndex` или `Series` с `datetime64`).

```python
import datetime as dt
import pandas as pd

pd.to_datetime(["2018-10-26 12:00:00", "2018-10-26 13:00:15"])
# DatetimeIndex(['2018-10-26 12:00:00', '2018-10-26 13:00:15'], dtype='datetime64[us]', freq=None)

```

---

## Основные параметры

### Входные данные, ошибки и порядок компонентов даты

* `arg` — число, строка, `datetime`, список/кортеж/массив, `Series`, `DataFrame` или словарь. Для `DataFrame` нужны как минимум столбцы `"year"` (в 4-значном формате), `"month"`, `"day"` (допускаются единственное/множественное число и сокращения вроде `"minute"`, `"second"`, `"ms"`, `"us"`, `"ns"`).
* `errors` (`'raise'` по умолчанию или `'coerce'`) — выбрасывать ошибку при сбое парсинга или превращать невалидные и выходящие за границы значения в `NaT`.
* `dayfirst` (`False` по умолчанию) — нестрогий приоритет «день первым» (`"10/11/12"` -> `2012-11-10`).
* `yearfirst` (`False` по умолчанию) — нестрогий приоритет «год первым» (`"10/11/12"` -> `2010-11-12`). Если оба флага `True`, приоритет у `yearfirst`.

```python
df = pd.DataFrame({"year": [2015, 2016], "month": [2, 3], "day": [4, 5]})
pd.to_datetime(df)
# 0   2015-02-04
# 1   2016-03-05
# dtype: datetime64[us]

pd.to_datetime("invalid for Ymd", format="%Y%m%d", errors="coerce")
# NaT

```

### Формат (`format`), точность совпадения (`exact`) и числа (`unit`, `origin`)

* `format` — шаблон `strftime` (например, `"%d/%m/%Y"`), либо спецстроки `"ISO8601"` и `"mixed"` (индивидуальный подбор формата для элементов; лучше сочетать с `dayfirst`). В отличие от `strptime`, `"%f"` разбирает доли секунды вплоть до наносекунд; недостающие компоненты по умолчанию берутся с `1900-01-01 00:00:00`. Для `DataFrame` игнорируется; передача чисел вместе с `format` устарела с 3.1.0 (сначала приводите к строке).
* `exact` (`True` по умолчанию) — требовать точное совпадение шаблона (`False` ищет шаблон в любом месте строки; несовместим с `'ISO8601'` и `'mixed'`).
* `unit` и `origin` — работают **только для числовых входов** (не влияют на строковый `format` и не округляют готовые даты — для этого используют `.dt.as_unit()`, `.dt.floor()`, `.dt.normalize()`). Единицы (`unit`): `'Y'`, `'M'`, `'W'`, `'D'`, `'h'`, `'m'`, `'s'`, `'ms'`, `'us'`, `'ns'`, `'ps'`, `'fs'`, `'as'`. Начало отсчёта (`origin`): по умолчанию `'unix'` (`1970-01-01`), `'julian'` (только при `unit='D'`, отсчёт с полудня 1 января 4713 г. до н. э.), дата/`Timestamp` или числовой сдвиг от эпохи.
* `cache` (`True` по умолчанию) — кэширует повторяющиеся значения при размере выборки от 50 элементов (может не работать/замедлять при значениях вне границ).

```python
pd.to_datetime(1490195805, unit="s")
# Timestamp('2017-03-22 15:16:45')

pd.to_datetime([1, 2, 3], unit="D", origin=pd.Timestamp("1960-01-01"))
# DatetimeIndex(['1960-01-02', '1960-01-03', '1960-01-04'], dtype='datetime64[us]', freq=None)

pd.to_datetime("2018-10-26 12:00:00.0000000011", format="%Y-%m-%d %H:%M:%S.%f")
# Timestamp('2018-10-26 12:00:00.000000001')

```

### Часовые пояса (`utc`) и типы возвращаемых значений

* `utc=False` по умолчанию: наивные даты остаются наивными, даты с единым смещением сохраняют смещение. Смешение наивных и часовых дат либо разных смещений (например, из-за перехода на летнее/зимнее время) вызовет `ValueError`.
* `utc=True`: принудительно приводит к поясу `UTC` (`+00:00`) — наивные локализуются как UTC, часовые пересчитываются в UTC; решает проблему смешанных смещений и поясов.
* **Возвращаемые типы и запасной вариант (`datetime.datetime`):** скаляр -> `Timestamp`, последовательность -> `DatetimeIndex`, `Series`/`DataFrame` -> `Series` с `datetime64` (пустые/null-значения -> `NaT`). Если элемент выходит за пределы `Timestamp.min`..`Timestamp.max` либо при `utc=False` встретились несовместимые смещения/типы, может вернуться `datetime.datetime` (в скаляре, `Index` или `Series` с `dtype=object`). Для чисел с плавающей точкой (`float`) возможна потеря точности из-за округления — для точных эпох берите `int64`.

```python
pd.to_datetime(["2018-10-26 12:00 -0530", "2018-10-26 12:00 -0500"], utc=True)
# DatetimeIndex(['2018-10-26 17:30:00+00:00', '2018-10-26 17:00:00+00:00'],
#               dtype='datetime64[us, UTC]', freq=None)

# Если нужен Series со смешанными смещениями и dtype=object
ser = pd.Series(["2020-10-25 02:00 +0200", "2020-10-25 04:00 +0100"])
ser.apply(lambda x: dt.datetime.strptime(x, "%Y-%m-%d %H:%M %z"))
# 0    2020-10-25 02:00:00+02:00
# 1    2020-10-25 04:00:00+01:00
# dtype: object

```
# `pandas.to_datetime`

Преобразует скаляр, последовательность, `Series`, `DataFrame` или словареподобный объект в объекты даты/времени pandas (`Timestamp`, `DatetimeIndex` или `Series` с `datetime64`).

```python
import datetime as dt
import pandas as pd

pd.to_datetime(["2018-10-26 12:00:00", "2018-10-26 13:00:15"])
# DatetimeIndex(['2018-10-26 12:00:00', '2018-10-26 13:00:15'], dtype='datetime64[us]', freq=None)

```

---

## Основные параметры

### Входные данные, ошибки и порядок компонентов даты

* `arg` — число, строка, `datetime`, список/кортеж/массив, `Series`, `DataFrame` или словарь. Для `DataFrame` нужны как минимум столбцы `"year"` (в 4-значном формате), `"month"`, `"day"` (допускаются единственное/множественное число и сокращения вроде `"minute"`, `"second"`, `"ms"`, `"us"`, `"ns"`).
* `errors` (`'raise'` по умолчанию или `'coerce'`) — выбрасывать ошибку при сбое парсинга или превращать невалидные и выходящие за границы значения в `NaT`.
* `dayfirst` (`False` по умолчанию) — нестрогий приоритет «день первым» (`"10/11/12"` -> `2012-11-10`).
* `yearfirst` (`False` по умолчанию) — нестрогий приоритет «год первым» (`"10/11/12"` -> `2010-11-12`). Если оба флага `True`, приоритет у `yearfirst`.

```python
df = pd.DataFrame({"year": [2015, 2016], "month": [2, 3], "day": [4, 5]})
pd.to_datetime(df)
# 0   2015-02-04
# 1   2016-03-05
# dtype: datetime64[us]

pd.to_datetime("invalid for Ymd", format="%Y%m%d", errors="coerce")
# NaT

```

### Формат (`format`), точность совпадения (`exact`) и числа (`unit`, `origin`)

* `format` — шаблон `strftime` (например, `"%d/%m/%Y"`), либо спецстроки `"ISO8601"` и `"mixed"` (индивидуальный подбор формата для элементов; лучше сочетать с `dayfirst`). В отличие от `strptime`, `"%f"` разбирает доли секунды вплоть до наносекунд; недостающие компоненты по умолчанию берутся с `1900-01-01 00:00:00`. Для `DataFrame` игнорируется; передача чисел вместе с `format` устарела с 3.1.0 (сначала приводите к строке).
* `exact` (`True` по умолчанию) — требовать точное совпадение шаблона (`False` ищет шаблон в любом месте строки; несовместим с `'ISO8601'` и `'mixed'`).
* `unit` и `origin` — работают **только для числовых входов** (не влияют на строковый `format` и не округляют готовые даты — для этого используют `.dt.as_unit()`, `.dt.floor()`, `.dt.normalize()`). Единицы (`unit`): `'Y'`, `'M'`, `'W'`, `'D'`, `'h'`, `'m'`, `'s'`, `'ms'`, `'us'`, `'ns'`, `'ps'`, `'fs'`, `'as'`. Начало отсчёта (`origin`): по умолчанию `'unix'` (`1970-01-01`), `'julian'` (только при `unit='D'`, отсчёт с полудня 1 января 4713 г. до н. э.), дата/`Timestamp` или числовой сдвиг от эпохи.
* `cache` (`True` по умолчанию) — кэширует повторяющиеся значения при размере выборки от 50 элементов (может не работать/замедлять при значениях вне границ).

```python
pd.to_datetime(1490195805, unit="s")
# Timestamp('2017-03-22 15:16:45')

pd.to_datetime([1, 2, 3], unit="D", origin=pd.Timestamp("1960-01-01"))
# DatetimeIndex(['1960-01-02', '1960-01-03', '1960-01-04'], dtype='datetime64[us]', freq=None)

pd.to_datetime("2018-10-26 12:00:00.0000000011", format="%Y-%m-%d %H:%M:%S.%f")
# Timestamp('2018-10-26 12:00:00.000000001')

```

### Часовые пояса (`utc`) и типы возвращаемых значений

* `utc=False` по умолчанию: наивные даты остаются наивными, даты с единым смещением сохраняют смещение. Смешение наивных и часовых дат либо разных смещений (например, из-за перехода на летнее/зимнее время) вызовет `ValueError`.
* `utc=True`: принудительно приводит к поясу `UTC` (`+00:00`) — наивные локализуются как UTC, часовые пересчитываются в UTC; решает проблему смешанных смещений и поясов.
* **Возвращаемые типы и запасной вариант (`datetime.datetime`):** скаляр -> `Timestamp`, последовательность -> `DatetimeIndex`, `Series`/`DataFrame` -> `Series` с `datetime64` (пустые/null-значения -> `NaT`). Если элемент выходит за пределы `Timestamp.min`..`Timestamp.max` либо при `utc=False` встретились несовместимые смещения/типы, может вернуться `datetime.datetime` (в скаляре, `Index` или `Series` с `dtype=object`). Для чисел с плавающей точкой (`float`) возможна потеря точности из-за округления — для точных эпох берите `int64`.

```python
pd.to_datetime(["2018-10-26 12:00 -0530", "2018-10-26 12:00 -0500"], utc=True)
# DatetimeIndex(['2018-10-26 17:30:00+00:00', '2018-10-26 17:00:00+00:00'],
#               dtype='datetime64[us, UTC]', freq=None)

# Если нужен Series со смешанными смещениями и dtype=object
ser = pd.Series(["2020-10-25 02:00 +0200", "2020-10-25 04:00 +0100"])
ser.apply(lambda x: dt.datetime.strptime(x, "%Y-%m-%d %H:%M %z"))
# 0    2020-10-25 02:00:00+02:00
# 1    2020-10-25 04:00:00+01:00
# dtype: object

```
# `pandas.cut`

Разбивает одномерный массив или `Series` на дискретные интервалы (корзины), переводя непрерывные данные в категориальные.

```python
import numpy as np
import pandas as pd

pd.cut(np.array([1, 7, 5, 4, 6, 3]), 3)
# [(0.994, 3.0], (5.0, 7.0], (3.0, 5.0], (3.0, 5.0], (5.0, 7.0], (0.994, 3.0]]
# Categories (3, interval[float64, right]): [(0.994, 3.0] < (3.0, 5.0] < (5.0, 7.0]]

```

---

## Параметры `pandas.cut`

* `x` — одномерный массив (`ndarray`) или `Series`. Значения `NA` и элементы вне границ интервалов становятся `NA` в результате.
* `bins` — число интервалов равной ширины (`int`, диапазон расширяется на `0.1%` с каждого края, чтобы включить минимум и максимум `x`), последовательность границ (без расширения диапазона; границы можно получить через `np.histogram_bin_edges()`) или непересекающийся `IntervalIndex` (игнорирует `right` и `labels`).
* `right` (`True` по умолчанию) — включает ли интервал правую границу (`(1, 2], ...` при `True`; `[1, 2), ...` при `False`).
* `labels` (`None` по умолчанию) — массив меток той же длины, что и число корзин, либо `False` для возврата целых индексов корзин (`True` вызывает ошибку; при `ordered=False` метки обязательны).
* `retbins` (`False` по умолчанию) — возвращает кортеж `(результат, границы)`.
* `precision` (`3` по умолчанию) — точность округления границ в подписях интервалов.
* `include_lowest` (`False` по умолчанию) — включает ли первый интервал значение, равное левой границе первого бина (нижняя граница при этом слегка занижается; не действует при `right=False` и при `IntervalIndex`).
* `duplicates` (`'raise'` по умолчанию) — `'raise'` или `'drop'` для неуникальных границ.
* `ordered` (`True` по умолчанию) — делает категории упорядоченными (`False` позволяет неуникальные метки, но требует передать `labels`).

---

## Типы возвращаемых значений и примеры

Если `retbins=True`, возвращается пара `(out, bins)`. Для `out`:

* `labels=None` или последовательность меток: `Series` (с типом `category`) для входной `Series` либо `Categorical` для прочих входов.
* `labels=False`: `Series` или одномерный `ndarray` с номерами корзин (при наличии `NA` может иметь тип с плавающей точкой, как в примере ниже).

```python
s = pd.Series(np.array([2, 4, 6, 8, 10]), index=["a", "b", "c", "d", "e"])

# Метки и упорядоченность
pd.cut(np.array([1, 7, 5, 4, 6, 3]), 3, labels=["bad", "medium", "good"])
# ['bad', 'good', 'medium', 'medium', 'good', 'bad']
# Categories (3, str): ['bad' < 'medium' < 'good']

# Номера корзин и возврат границ
pd.cut(s, [0, 2, 4, 6, 8, 10], labels=False, retbins=True, right=False)
# (a    1.0
#  b    2.0
#  c    3.0
#  d    4.0
#  e    NaN
#  dtype: float64,
#  array([ 0,  2,  4,  6,  8, 10]))

# Удаление дубликатов в границах
pd.cut(s, [0, 2, 4, 6, 10, 10], labels=False, retbins=True, right=False, duplicates="drop")
# (a    1.0
#  b    2.0
#  c    3.0
#  d    3.0
#  e    NaN
#  dtype: float64,
#  array([ 0,  2,  4,  6, 10]))

# Явный IntervalIndex: значения между интервалами или вне их -> NaN
intervals = pd.IntervalIndex.from_tuples([(0, 1), (2, 3), (4, 5)])
pd.cut([0, 0.5, 1.5, 2.5, 4.5], intervals)
# [NaN, (0.0, 1.0], NaN, (2.0, 3.0], (4.0, 5.0]]
# Categories (3, interval[int64, right]): [(0, 1] < (2, 3] < (4, 5]]

```
# `pandas.DataFrame.sort_values`

Сортирует `DataFrame` по значениям в одном или нескольких столбцах/метках вдоль выбранной оси.

```python
import numpy as np
import pandas as pd

df = pd.DataFrame(
    {
        "col1": ["A", "A", "B", np.nan, "D", "C"],
        "col2": [2, 1, 9, 8, 7, 4],
        "col3": [0, 1, 9, 4, 2, 3],
        "col4": ["a", "B", "c", "D", "e", "F"],
    }
)

df.sort_values(by=["col1"])
#   col1  col2  col3 col4
# 0    A     2     0    a
# 1    A     1     1    B
# 2    B     9     9    c
# 5    C     4     3    F
# 4    D     7     2    e
# 3  NaN     8     4    D

```

---

## Параметры `DataFrame.sort_values`

* `by` — строка или список имён столбцов/меток (при `axis=0` / `'index'` допускаются уровни индекса и/или имена столбцов; при `axis=1` / `'columns'` — уровни столбцов и/или метки индекса).
* `axis` (`0` по умолчанию) — `0` (`'index'`) или `1` (`'columns'`).
* `ascending` (`True` по умолчанию) — `bool` или список `bool` той же длины, что и `by`, для задания порядка по каждому ключу.
* `inplace` (`False` по умолчанию) — изменить объект на месте или вернуть новый `DataFrame`. **Устарело с версии 3.1.0** (будет удалено в pandas 4.0 по PDEP-8).
* `kind` (`'quicksort'` по умолчанию) — `'quicksort'`, `'mergesort'`, `'heapsort'`, `'stable'`. Стабильную сортировку (сохраняющую относительный порядок равных ключей) дают только `'mergesort'` и `'stable'`; для `DataFrame` параметр применяется только при сортировке по одному столбцу или метке.
* `na_position` (`'last'` по умолчанию) — `'first'` или `'last'` для размещения значений `NaN` / `NA`.
* `ignore_index` (`False` по умолчанию) — при `True` перенумеровывает результирующую ось как `0, 1, ..., n - 1`.
* `key` (`None` по умолчанию) — векторизованная функция `Series -> Series` той же формы, применяемая независимо к каждому столбцу из `by` перед сравнением значений.

---

## Примеры использования

```python
# Сортировка по нескольким столбцам
df.sort_values(by=["col1", "col2"])
#   col1  col2  col3 col4
# 1    A     1     1    B
# 0    A     2     0    a
# 2    B     9     9    c
# 5    C     4     3    F
# 4    D     7     2    e
# 3  NaN     8     4    D

# По убыванию с размещением NA в начале
df.sort_values(by="col1", ascending=False, na_position="first")
#   col1  col2  col3 col4
# 3  NaN     8     4    D
# 4    D     7     2    e
# 5    C     4     3    F
# 2    B     9     9    c
# 0    A     2     0    a
# 1    A     1     1    B

# Пользовательский ключ (без учёта регистра)
df.sort_values(by="col4", key=lambda col: col.str.lower())
#   col1  col2  col3 col4
# 0    A     2     0    a
# 1    A     1     1    B
# 2    B     9     9    c
# 3  NaN     8     4    D
# 4    D     7     2    e
# 5    C     4     3    F

```
# `pandas.DataFrame.nsmallest`

Возвращает первые `n` строк с наименьшими значениями по указанным столбцам в порядке возрастания. Остальные столбцы сохраняются в результате, но в сортировке не участвуют.

По поведению метод эквивалентен `df.sort_values(columns, ascending=True).head(n)`, но работает быстрее.

```python
import pandas as pd

df = pd.DataFrame(
    {
        "population": [59000000, 65000000, 434000, 434000, 434000, 337000, 337000, 11300, 11300],
        "GDP": [1937894, 2583560, 12011, 4520, 12128, 17036, 182, 38, 311],
        "alpha-2": ["IT", "FR", "MT", "MV", "BN", "IS", "NR", "TV", "AI"],
    },
    index=["Italy", "France", "Malta", "Maldives", "Brunei", "Iceland", "Nauru", "Tuvalu", "Anguilla"],
)

df.nsmallest(3, "population")
#           population    GDP alpha-2
# Tuvalu         11300     38      TV
# Anguilla       11300    311      AI
# Iceland        337000  17036      IS

```

---

## Параметры `DataFrame.nsmallest`

* `n` (`int`) — количество строк для отбора.
* `columns` (`str` или `list[str]`) — имя столбца или список имён столбцов, по которым упорядочиваются значения.
* `keep` (`'first'`, `'last'`, `'all'`; по умолчанию `'first'`) — правило обработки дубликатов:
* `'first'` — берёт первое встретившееся значение.
* `'last'` — разрешает совпадения в обратном порядке (с конца).
* `'all'` — сохраняет все строки, равные по значению последнему (наибольшему из отобранных) элементу, даже если строк окажется больше `n`.



---

## Примеры использования

```python
# Обратный порядок при совпадениях (keep='last')
df.nsmallest(3, "population", keep="last")
#           population  GDP alpha-2
# Anguilla       11300  311      AI
# Tuvalu         11300   38      TV
# Nauru          337000  182      NR

# Сохранение всех совпадений на границе n (keep='all')
df.nsmallest(3, "population", keep="all")
#           population    GDP alpha-2
# Tuvalu         11300     38      TV
# Anguilla       11300    311      AI
# Iceland        337000  17036      IS
# Nauru          337000  182      NR

# Сортировка по нескольким столбцам
df.nsmallest(3, ["population", "GDP"])
#           population  GDP alpha-2
# Tuvalu         11300   38      TV
# Anguilla       11300  311      AI
# Nauru          337000  182      NR

```
# `pandas.DataFrame.nlargest`

Возвращает первые `n` строк с наибольшими значениями по указанным столбцам в порядке убывания. Остальные столбцы включаются в результат, но в сортировке не участвуют.

По результату метод эквивалентен `df.sort_values(columns, ascending=False).head(n)`, но работает быстрее. Не поддерживает столбцы неподходящих типов — например, при указании столбцов с `object` или `category` выбрасывается `TypeError`.

```python
import pandas as pd

df = pd.DataFrame(
    {
        "population": [59000000, 65000000, 434000, 434000, 434000, 337000, 11300, 11300, 11300],
        "GDP": [1937894, 2583560, 12011, 4520, 12128, 17036, 182, 38, 311],
        "alpha-2": ["IT", "FR", "MT", "MV", "BN", "IS", "NR", "TV", "AI"],
    },
    index=["Italy", "France", "Malta", "Maldives", "Brunei", "Iceland", "Nauru", "Tuvalu", "Anguilla"],
)

df.nlargest(3, "population")
#         population      GDP alpha-2
# France    65000000  2583560      FR
# Italy     59000000  1937894      IT
# Malta       434000    12011      MT

```

---

## Параметры `DataFrame.nlargest`

* `n` (`int`) — число возвращаемых строк.
* `columns` (хэшируемый объект или последовательность таких объектов) — имя столбца или последовательность имён столбцов для сортировки.
* `keep` (`'first'`, `'last'`, `'all'`; по умолчанию `'first'`) — правило при совпадении значений (дубликатах):
* `'first'` — приоритет у первых встретившихся записей.
* `'last'` — приоритет у последних встретившихся записей.
* `'all'` — сохраняет все строки со значением, равным наименьшему из отобранных элементов (даже если итоговых строк станет больше `n`; при этом метод не гарантирует отбор `n` уникальных значений).



---

## Примеры использования

```python
# Приоритет последних дубликатов (keep='last')
df.nlargest(3, "population", keep="last")
#         population      GDP alpha-2
# France    65000000  2583560      FR
# Italy     59000000  1937894      IT
# Brunei      434000    12128      BN

# Все строки, равные пограничному значению (keep='all')
df.nlargest(3, "population", keep="all")
#           population      GDP alpha-2
# France      65000000  2583560      FR
# Italy       59000000  1937894      IT
# Malta         434000    12011      MT
# Maldives      434000     4520      MV
# Brunei        434000    12128      BN

# Сортировка по нескольким столбцам
df.nlargest(3, ["population", "GDP"])
#         population      GDP alpha-2
# France    65000000  2583560      FR
# Italy     59000000  1937894      IT
# Brunei      434000    12128      BN

```
# `pandas.DataFrame.nlargest`

Возвращает первые `n` строк с наибольшими значениями по указанным столбцам в порядке убывания. Остальные столбцы включаются в результат, но в сортировке не участвуют.

По результату метод эквивалентен `df.sort_values(columns, ascending=False).head(n)`, но работает быстрее. Не поддерживает столбцы неподходящих типов — например, при указании столбцов с `object` или `category` выбрасывается `TypeError`.

```python
import pandas as pd

df = pd.DataFrame(
    {
        "population": [59000000, 65000000, 434000, 434000, 434000, 337000, 11300, 11300, 11300],
        "GDP": [1937894, 2583560, 12011, 4520, 12128, 17036, 182, 38, 311],
        "alpha-2": ["IT", "FR", "MT", "MV", "BN", "IS", "NR", "TV", "AI"],
    },
    index=["Italy", "France", "Malta", "Maldives", "Brunei", "Iceland", "Nauru", "Tuvalu", "Anguilla"],
)

df.nlargest(3, "population")
#         population      GDP alpha-2
# France    65000000  2583560      FR
# Italy     59000000  1937894      IT
# Malta       434000    12011      MT

```

---

## Параметры `DataFrame.nlargest`

* `n` (`int`) — число возвращаемых строк.
* `columns` (хэшируемый объект или последовательность таких объектов) — имя столбца или последовательность имён столбцов для сортировки.
* `keep` (`'first'`, `'last'`, `'all'`; по умолчанию `'first'`) — правило при совпадении значений (дубликатах):
* `'first'` — приоритет у первых встретившихся записей.
* `'last'` — приоритет у последних встретившихся записей.
* `'all'` — сохраняет все строки со значением, равным наименьшему из отобранных элементов (даже если итоговых строк станет больше `n`; при этом метод не гарантирует отбор `n` уникальных значений).



---

## Примеры использования

```python
# Приоритет последних дубликатов (keep='last')
df.nlargest(3, "population", keep="last")
#         population      GDP alpha-2
# France    65000000  2583560      FR
# Italy     59000000  1937894      IT
# Brunei      434000    12128      BN

# Все строки, равные пограничному значению (keep='all')
df.nlargest(3, "population", keep="all")
#           population      GDP alpha-2
# France      65000000  2583560      FR
# Italy       59000000  1937894      IT
# Malta         434000    12011      MT
# Maldives      434000     4520      MV
# Brunei        434000    12128      BN

# Сортировка по нескольким столбцам
df.nlargest(3, ["population", "GDP"])
#         population      GDP alpha-2
# France    65000000  2583560      FR
# Italy     59000000  1937894      IT
# Brunei      434000    12128      BN

```

[Разбор методов nlargest и nsmallest в pandas](https://www.youtube.com/watch?v=pVrmOMCnctA)

Видео наглядно показывает работу `nlargest` и `nsmallest` и сравнивает их с альтернативными способами отбора крайних значений.

# `pandas.DataFrame.set_index` —  

Задаёт индекс (метки строк) `DataFrame` на основе существующих столбцов или массивов подходящей длины — заменяя текущий индекс или дополняя его.

```python
import pandas as pd

df = pd.DataFrame(
    {
        "month": [1, 4, 7, 10],
        "year": [2012, 2014, 2013, 2014],
        "sale": [55, 40, 84, 31],
    }
)

df.set_index("month")
#        year  sale
# month
# 1      2012    55
# 4      2014    40
# 7      2013    84
# 10     2014    31

```

---

## Параметры `DataFrame.set_index`

* `keys` — ключ столбца, массив той же длины (`Series`, `Index`, `np.ndarray`, `Iterator`) или список из любого сочетания ключей столбцов и массивов (позволяет собрать `MultiIndex`).
* `drop` (`True` по умолчанию) — удалять ли из столбцов данные, перенесённые в индекс.
* `append` (`False` по умолчанию) — добавлять ли новые ключи к текущему индексу (`True`) или заменить текущий индекс (`False`).
* `inplace` (`False` по умолчанию) — изменять `DataFrame` на месте или вернуть новый. **Устарело с версии 3.1.0** (будет удалено в pandas 4.0 по PDEP-8).
* `verify_integrity` (`False` по умолчанию) — проверять ли индекс на дубликаты сразу. **Устарело с версии 3.0.0** (будет удалено в будущей версии; вместо этого проверяйте `result.index.is_unique`).

---

## Важные особенности и примеры

* **Частота (`freq`):** столбцы и `Series` не хранят `freq`, поэтому у `DatetimeIndex` или `TimedeltaIndex`, собранного из столбца, `freq` будет `None` (при необходимости задайте `.index.freq` вручную). Если передать `Index` напрямую в `keys`, его `freq` сохраняется.

```python
# MultiIndex из двух столбцов
df.set_index(["year", "month"])
#             sale
# year  month
# 2012  1     55
# 2014  4     40
# 2013  7     84
# 2014  10    31

# MultiIndex из Index и столбца
df.set_index([pd.Index([1, 2, 3, 4]), "year"])
#          month  sale
#    year
# 1  2012  1      55
# 2  2014  4      40
# 3  2013  7      84
# 4  2014  10     31

# MultiIndex из двух Series
s = pd.Series([1, 2, 3, 4])
df.set_index([s, s**2])
#       month  year  sale
# 1 1       1  2012    55
# 2 4       4  2014    40
# 3 9       7  2013    84
# 4 16     10  2014    31

# Добавление уровня к существующему индексу
df.set_index("month").set_index("year", append=True)
#               sale
# month  year
# 1      2012    55
# 4      2014    40
# 7      2013    84
# 10     2014    31

```

pandas.Series.value_counts
Series.value_counts(normalize=False, sort=True, ascending=False, bins=None, dropna=True)[source]
Return a Series containing counts of unique values.

The resulting object will be in descending order so that the first element is the most frequently-occurring element. Excludes NA values by default.

Parameters:
normalizebool, default False
If True then the object returned will contain the relative frequencies of the unique values.

sortbool, default True
Stable sort by frequencies when True. Preserve the order of the data when False.

Changed in version 3.0.0: Prior to 3.0.0, the sort was unstable.

ascendingbool, default False
Sort in ascending order.

binsint, optional
Rather than count values, group them into half-open bins, a convenience for pd.cut, only works with numeric data.

dropnabool, default True
Don’t include counts of NaN.

Returns:
Series
Series containing counts of unique values.

See also

Series.count
Number of non-NA elements in a Series.

DataFrame.count
Number of non-NA elements in a DataFrame.

DataFrame.value_counts
Equivalent method on DataFrames.

Examples

index = pd.Index([3, 1, 2, 3, 4, np.nan])
index.value_counts()
3.0    2
1.0    1
2.0    1
4.0    1
Name: count, dtype: int64
With normalize set to True, returns the relative frequency by dividing all values by the sum of values.

s = pd.Series([3, 1, 2, 3, 4, np.nan])
s.value_counts(normalize=True)
3.0    0.4
1.0    0.2
2.0    0.2
4.0    0.2
Name: proportion, dtype: float64
bins

Bins can be useful for going from a continuous variable to a categorical variable; instead of counting unique apparitions of values, divide the index in the specified number of half-open bins.

s.value_counts(bins=3)
(0.996, 2.0]    2
(2.0, 3.0]      2
(3.0, 4.0]      1
Name: count, dtype: int64
dropna

With dropna set to False we can also see NaN index values.

s.value_counts(dropna=False)
3.0    2
1.0    1
2.0    1
4.0    1
NaN    1
Name: count, dtype: int64
Categorical Dtypes

Rows with categorical type will be counted as one group if they have same categories and order. In the example below, even though a, c, and d all have the same data types of category, only c and d will be counted as one group since a doesn’t have the same categories.

df = pd.DataFrame({"a": [1], "b": ["2"], "c": [3], "d": [3]})
df = df.astype({"a": "category", "c": "category", "d": "category"})
df
   a  b  c  d
0  1  2  3  3
df.dtypes
a    category
b      str
c    category
d    category
dtype: object
df.dtypes.value_counts()
category    2
category    1
str         1
Name: count, dtype: int64

# `pandas.Series.describe` —  

Формирует описательную статистику распределения элементов `Series` (без учёта `NaN`). Состав метрик зависит от типа данных (`dtype`) ряда.

```python
import pandas as pd

s = pd.Series([1, 2, 3])
s.describe()
# count    3.0
# mean     2.0
# std      1.0
# min      1.0
# 25%      1.5
# 50%      2.0
# 75%      2.5
# max      3.0
# dtype: float64

```

---

## Параметры `Series.describe`

* `percentiles` — последовательность чисел от `0` до `1` для расчёта квантилей (по умолчанию `None` -> `25%`, `50%` [медиана] и `75%`).
* `include` / `exclude` — на `Series` не влияют; **устарели** и будут удалены в будущей версии.

---

## Метрики по типам данных и примеры

* **Числовые типы (`numeric`):** `count`, `mean`, `std`, `min`, выбранные перцентили (по умолчанию `25%`, `50%`, `75%`), `max`.
* **Объектные / строковые типы (`object` и т. п.):** `count`, `unique` (число уникальных значений), `top` (наиболее частое значение; при равенстве максимумов выбирается одно из них), `freq` (число вхождений `top`).
* **Типы дат и времени (`datetime`):** `count`, `mean`, `min`, выбранные перцентили, `max` (вычисляются по временным меткам).

```python
import numpy as np

# Строковый / object Series
s_obj = pd.Series(["a", "a", "b", "c"])
s_obj.describe()
# count     4
# unique    3
# top       a
# freq      2
# dtype: object

# Series с датами и заданными перцентилями
s_dt = pd.Series(
    [
        np.datetime64("2000-01-01"),
        np.datetime64("2010-01-01"),
        np.datetime64("2010-01-01"),
    ]
)
s_dt.describe(percentiles=[0.1, 0.9])
# count                      3
# mean     2006-09-01 08:00:00
# min      2000-01-01 00:00:00
# 10%      2002-01-01 00:00:00
# 50%      2010-01-01 00:00:00
# 90%      2010-01-01 00:00:00
# max      2010-01-01 00:00:00
# dtype: object

```
# `pandas.Series.mode` —  

Возвращает моду (наиболее часто встречающееся значение или несколько значений при равенстве максимума частот) в виде `Series` в отсортированном порядке. Всегда возвращает `Series`, даже если мода одна.

```python
import pandas as pd

s = pd.Series([2, 4, 2, 2, 4, None])
s.mode()
# 0    2.0
# dtype: float64

```

---

## Параметр `Series.mode`

* `dropna` (`True` по умолчанию) — не учитывать `NaN` / `NaT` при подсчёте частот (`dropna=False` включает пропуски в подсчёт).

---

## Примеры использования

```python
# Несколько мод (возвращаются в отсортированном порядке)
s_multi = pd.Series([2, 4, 8, 2, 4, None])
s_multi.mode()
# 0    2.0
# 1    4.0
# dtype: float64

# Учёт пропущенных значений (dropna=False)
s_na = pd.Series([2, 4, None, None, 4, None])
s_na.mode(dropna=False)
# 0   NaN
# dtype: float64

# Исключение пропущенных значений (по умолчанию dropna=True)
s_na.mode()
# 0    4.0
# dtype: float64

```

# `pandas.DataFrame.reset_index` —  

Сбрасывает индекс (или указанные уровни `MultiIndex`) на стандартный целочисленный индекс `0, 1, ..., n - 1`, перенося старый индекс в столбцы по умолчанию (`drop=False`) либо отбрасывая его (`drop=True`).

```python
import numpy as np
import pandas as pd

df = pd.DataFrame(
    [("bird", 389.0), ("bird", 24.0), ("mammal", 80.5), ("mammal", np.nan)],
    index=["falcon", "parrot", "lion", "monkey"],
    columns=("class", "max_speed"),
)

df.reset_index()
#     index   class  max_speed
# 0  falcon    bird      389.0
# 1  parrot    bird       24.0
# 2    lion  mammal       80.5
# 3  monkey  mammal        NaN

```

---

## Параметры `DataFrame.reset_index`

* `level` (`None` по умолчанию) — `int`, `str`, `tuple` или `list` уровней `MultiIndex` для сброса; при `None` сбрасываются все уровни.
* `drop` (`False` по умолчанию) — если `True`, не превращает сбрасываемый индекс в столбец, а просто заменяет на индекс по умолчанию.
* `inplace` (`False` по умолчанию) — изменять объект на месте или вернуть новый. **Устарело с версии 3.1.0** (будет удалено в pandas 4.0 по PDEP-8).
* `col_level` (`0` по умолчанию) — при мультииндексе столбцов указывает уровень (`int` или `str`), в который вставляется имя индекса.
* `col_fill` (`''` по умолчанию) — заполнитель для остальных уровней столбцов при вставке в `col_level` (если `None`, повторяется имя индекса; если указать несуществующее имя уровня, создаётся новый уровень).
* `allow_duplicates` (`False` по умолчанию) — разрешает создание дублирующихся имён столбцов.
* `names` (`None` по умолчанию) — `int`, `str` или одномерный список для переименования столбца/столбцов, в которые попадает индекс (для `MultiIndex` длина списка должна совпадать с числом сбрасываемых уровней).

---

## Примеры и важные нюансы

* **Потеря `freq`:** столбцы не хранят частоту (`freq`), поэтому у `DatetimeIndex` или `TimedeltaIndex` при переносе в столбец `freq` теряется и не восстанавливается обратным вызовом `set_index()`.

```python
# Отбросить старый индекс без добавления столбца
df.reset_index(drop=True)
#     class  max_speed
# 0    bird      389.0
# 1    bird       24.0
# 2  mammal       80.5
# 3  mammal        NaN

# Работа с MultiIndex по строкам и столбцам
idx = pd.MultiIndex.from_tuples(
    [("bird", "falcon"), ("bird", "parrot"), ("mammal", "lion"), ("mammal", "monkey")],
    names=["class", "name"],
)
cols = pd.MultiIndex.from_tuples([("speed", "max"), ("species", "type")])
df_multi = pd.DataFrame(
    [(389.0, "fly"), (24.0, "fly"), (80.5, "run"), (np.nan, "jump")],
    index=idx,
    columns=cols,
)

df_multi.reset_index(level="class", col_level=1, col_fill="species")
#                species  speed species
#                  class    max    type
# name
# falcon            bird  389.0     fly
# parrot            bird   24.0     fly
# lion            mammal   80.5     run
# monkey          mammal    NaN    jump

```

# `pandas.DataFrame.loc` —  

Обращается к группе строк и столбцов по меткам (`label`) или булеву массиву. Для `.loc[]` числовые ключи всегда считаются метками индекса, а не позициями; при срезах по меткам **обе границы включаются** (в отличие от обычных срезов Python).

```python
import pandas as pd

df = pd.DataFrame(
    [[1, 2], [4, 5], [7, 8]],
    index=["cobra", "viper", "sidewinder"],
    columns=["max_speed", "shield"],
)

df.loc["cobra":"viper", "max_speed"]
# cobra    1
# viper    4
# Name: max_speed, dtype: int64

```

---

## Допустимые типы ключей и ошибки

* **Одна метка** (`'viper'`, `7` или кортеж `('cobra', 'mark ii')`) — для строки возвращает `Series`, для внешнего уровня `MultiIndex` — `DataFrame`, для пересечения строки и столбца — скаляр.
* **Список или массив меток** (`[['viper', 'sidewinder']]` или `[[('cobra', 'mark ii')]]`) — сохраняет форму `DataFrame`.
* **Срез по меткам** (`'a':'f'`, `7:9`, `('cobra', 'mark i'):('viper', 'mark ii')`) — включает начало и конец.
* **Булев массив или `Series**` — массив той же длины или `Series` с индексом (выравнивается по индексу перед фильтрацией; при несовместимом индексе возникает `IndexingError`). Несколько условий объединяют через `&` (И) и `|` (ИЛИ), оборачивая каждое условие в круглые скобки `(...)`.
* **Выравниваемый `Index**` — результирующий индекс берётся из переданного `Index`.
* **Вызываемый объект (`callable`)** — функция от `df`, возвращающая любой допустимый индексатор.
* **Явный выбор оси:** `df.loc(axis=0)[...]` или `df.loc(axis=1)[...]`.
* **Исключения:** `KeyError`, если метка не найдена; `IndexingError`, если индексирующую `Series` нельзя выровнять по индексу таблицы.

---

## Изменение значений и работа с `MultiIndex`

* **Присваивание и выравнивание:** при присваивании `Series` или другого `DataFrame` значения сопоставляются **по меткам индекса**, а не по позиции или порядку строк. При добавлении нового столбца через `df.loc[:, "B"] = s` отсутствующие в `s` метки получают `NaN`, а тип столбца может стать вещественным (`float64`).
* **Условия и составные присваивания:** поддерживаются присваивание по маске (`df.loc[df["shield"] > 35] = 0`) и операции на месте (`df.loc["viper", "shield"] += 5`).

```python
# Логические условия с обязательными скобками
df.loc[(df["max_speed"] > 1) & (df["shield"] < 8)]
#        max_speed  shield
# viper          4       5

# Выравнивание Series по меткам индекса при присваивании
df_num = pd.DataFrame({"A": [1, 2, 3]}, index=[0, 1, 2])
s = pd.Series([10, 20], index=[1, 0])
df_num.loc[:, "B"] = s
#    A     B
# 0  1  20.0
# 1  2  10.0
# 2  3   NaN

# MultiIndex: выбор по кортежу и срез между кортежами
tuples = [
    ("cobra", "mark i"),
    ("cobra", "mark ii"),
    ("sidewinder", "mark i"),
    ("sidewinder", "mark ii"),
    ("viper", "mark ii"),
    ("viper", "mark iii"),
]
df_multi = pd.DataFrame(
    [[12, 2], [0, 4], [10, 20], [1, 4], [7, 1], [16, 36]],
    columns=["max_speed", "shield"],
    index=pd.MultiIndex.from_tuples(tuples),
)
df_multi.loc[("cobra", "mark i") : ("viper", "mark ii")]
#                  max_speed  shield
# cobra      mark i         12       2
#            mark ii         0       4
# sidewinder mark i         10      20
#            mark ii         1       4
# viper      mark ii         7       1

```

# `pandas.DataFrame.groupby` —  

Группирует `DataFrame` по ключу, отображению, функции, `pd.Grouper` или уровню индекса по схеме *разделение — применение — объединение* (*split-apply-combine*). Внутри каждой группы сохраняется исходный порядок строк; группировка основана на хэшировании, а все значения `NA` сводятся в единую группу.

```python
import pandas as pd

df = pd.DataFrame(
    {
        "Animal": ["Falcon", "Falcon", "Parrot", "Parrot"],
        "Max Speed": [380.0, 370.0, 24.0, 26.0],
    }
)

df.groupby(["Animal"]).mean()
#         Max Speed
# Animal
# Falcon      375.0
# Parrot       25.0

```

---

## Параметры `DataFrame.groupby`

* `by` — задаёт ключи группировки:
* **метка столбца или список меток** — группировка по столбцам `DataFrame` (кортеж трактуется как один ключ).
* **функция** — вызывается для каждого элемента индекса объекта.
* **`dict` или `Series**` — используются значения объекта (для `Series` предварительно выполняется выравнивание индекса через `.align()`).
* **список или `ndarray` длины числа строк** — значения берутся напрямую как метки групп.
* **`pd.Grouper`** — правило группировки (например, по времени или уровню).


* `level` (`None` по умолчанию) — `int`, имя уровня или последовательность уровней для группировки по `MultiIndex`. Нельзя задавать одновременно с `by`.
* `as_index` (`True` по умолчанию) — при `True` метки групп становятся индексом результата; при `False` возвращаются как столбцы («SQL-стиль»). Не влияет на фильтрации (`head()`, `tail()`, `nth()`) и трансформации.
* `sort` (`True` по умолчанию) — сортировать ли ключи групп (`False` ускоряет работу и сохраняет порядок появления групп в исходных данных; с версии 2.0.0 при `sort=False` упорядоченный категориальный ключ больше не сортируется). Не влияет на `head()`, `tail()`, `nth()` и трансформации.
* `group_keys` (`True` по умолчанию с версии 2.0.0) — при вызове `.apply()` добавляет ключи групп в индекс результата, если он не совпадает с индексом/метками исходных данных.
* `observed` (`True` по умолчанию с версии 3.0.0) — для категориальных (`Categorical`) группировщиков при `True` выводит только фактически встретившиеся категории, при `False` — все категории.
* `dropna` (`True` по умолчанию) — при `True` отбрасывает строки/столбцы с `NA` в ключах групп; при `False` выделяет `NA` в отдельную группу.

---

## Примеры использования

```python
# Группировка по уровню MultiIndex
arrays = [
    ["Falcon", "Falcon", "Parrot", "Parrot"],
    ["Captive", "Wild", "Captive", "Wild"],
]
idx = pd.MultiIndex.from_arrays(arrays, names=("Animal", "Type"))
df_mi = pd.DataFrame({"Max Speed": [390.0, 350.0, 30.0, 20.0]}, index=idx)

df_mi.groupby(level="Type").mean()
#          Max Speed
# Type
# Captive      210.0
# Wild         185.0

# Учёт NA в ключе группы через dropna=False
df_na = pd.DataFrame([["a", 12, 12], [None, 12.3, 33.0], ["b", 12.3, 123], ["a", 1, 1]], columns=["a", "b", "c"])
df_na.groupby(by="a", dropna=False).sum()
#         b      c
# a
# a    13.0   13.0
# b    12.3  123.0
# NaN  12.3   33.0

# Управление ключами групп в индексе при .apply()
df.groupby("Animal", group_keys=False)[["Max Speed"]].apply(lambda x: x)
#    Max Speed
# 0      380.0
# 1      370.0
# 2       24.0
# 3       26.0

```
# Выгрузка результата `groupby` в CSV (`to_csv`)

Ошибка возникает потому, что `df.groupby('week')` возвращает объект `DataFrameGroupBy`, а не `DataFrame`. У него нет метода `.to_csv()`, `.reset_index()` или `.drop_duplicates()` — сначала нужно выполнить агрегацию (например, `.sum()`), которая вернёт обычный `DataFrame` или `Series`, и сохранить **результат агрегации**.

---

## Как получить таблицу `week,count` в CSV

Если цель — сохранить только столбцы `week` и `count` после `.sum()`:

```python
import pandas as pd

week_grouped = df.groupby("week")

# 1. Сохранить столбцы week и count (если week был в индексе после sum(), сбрасываем его)
(
    week_grouped["count"]
    .sum()
    .reset_index()
    .to_csv("week_grouped.csv", index=False)
)

# Альтернатива через полный sum() всех столбцов:
(
    week_grouped.sum()
    .reset_index()[["week", "count"]]
    .to_csv("week_grouped.csv", index=False)
)

```

---

## Частые ошибки в исходном фрагменте

* `week_grouped.sum()` вычисляет суммы, но никуда не сохраняется — на следующей строке `week_grouped` по-прежнему остаётся объектом `DataFrameGroupBy`.
* Вызовы `week_grouped.reset_index()` и `week_grouped.drop_duplicates()` падают с `AttributeError`, так как эти методы принадлежат `DataFrame`/`Series`, а не `DataFrameGroupBy`.
* `index=False` в `.to_csv(..., index=False)` убирает лишний столбец `0, 1, 2...` от `reset_index()`, чтобы в CSV остались ровно два столбца: `week` и `count`.

> Примечание: в современных версиях pandas (`2.x` / `3.x`) при вызове `.sum()` на `DataFrameGroupBy` без выбора столбцов поведение по умолчанию отличается от старых версий (`0.20.1`): если в таблице есть нечисловые столбцы (например, строки), суммировать лучше явный столбец `df.groupby("week")["count"].sum()` или передать `numeric_only=True`.


# `pandas.DataFrame.agg`

Выполняет одну или несколько агрегирующих операций вдоль указанной оси (`agg` псевдоним `aggregate`, рекомендуется использовать именно `agg`). В отличие от агрегаций `NumPy`, которые по умолчанию сводят весь массив в одно число, `DataFrame.agg` всегда работает вдоль заданной оси (`0` / `'index'` — по столбцам вниз; `1` / `'columns'` — по строкам поперёк).

```python
import numpy as np
import pandas as pd

df = pd.DataFrame(
    [[1, 2, 3], [4, 5, 6], [7, 8, 9], [np.nan, np.nan, np.nan]],
    columns=["A", "B", "C"],
)

df.agg(["sum", "min"])
#         A     B     C
# sum  12.0  15.0  18.0
# min   1.0   2.0   3.0

```

---

## Параметры и возвращаемые типы

* `func` — функция, имя функции строкой, список функций/имён (например, `["sum", "min"]`) либо словарь `{метка_оси: функция | список_функций}`. Пользовательская функция (UDF) не должна изменять (мутировать) переданный объект; при применении к оси ей передаётся `Series`.
* `axis` (`0` по умолчанию) — `0` или `'index'` (агрегация по каждому столбцу), `1` или `'columns'` (агрегация по каждой строке). При именованной агрегации с переименованием индекса допускается только `axis=0` / `'index'`.
* `*args`, `**kwargs` — позиционные и именованные аргументы, передаваемые в `func`.
* **Тип возврата:** для `DataFrame` одна функция возвращает `Series`, несколько функций или словарь/именованные агрегации возвращают `DataFrame` (для `Series.agg` с одной функцией возвращается скаляр).

---

## Варианты вызова и примеры

```python
# Разные наборы агрегаций для разных столбцов
df.agg({"A": ["sum", "min"], "B": ["min", "max"]})
#         A    B
# sum  12.0  NaN
# min   1.0  2.0
# max   NaN  8.0

# Именованная агрегация с заданием имён строк результата (только axis=0)
df.agg(x=("A", "max"), y=("B", "min"), z=("C", "mean"))
#      A    B    C
# x  7.0  NaN  NaN
# y  NaN  2.0  NaN
# z  NaN  NaN  6.0

# Агрегация по строкам (вдоль оси столбцов)
df.agg("mean", axis="columns")

# `pandas.DataFrame.drop_duplicates` — краткий конспект

Возвращает `DataFrame` с удалёнными повторяющимися строками. Индекс (включая временной) при поиске дубликатов игнорируется — для фильтрации по дубликатам в индексе применяют `~df.index.duplicated(...)`.

```python
import pandas as pd

df = pd.DataFrame(
    {
        "brand": ["Yum Yum", "Yum Yum", "Indomie", "Indomie", "Indomie"],
        "style": ["cup", "cup", "cup", "pack", "pack"],
        "rating": [4, 4, 3.5, 15, 5],
    }
)

df.drop_duplicates()
#      brand style  rating
# 0  Yum Yum   cup     4.0
# 2  Indomie   cup     3.5
# 3  Indomie  pack    15.0
# 4  Indomie  pack     5.0

```

---

## Параметры `DataFrame.drop_duplicates`

* `subset` (`None` по умолчанию) — метка столбца или итерируемый объект меток для проверки дубликатов (по умолчанию учитываются все столбцы). Указанные столбцы должны иметь хэшируемый тип, иначе возникает `TypeError`.
* `keep` (`'first'` по умолчанию) — определяет, какие дубликаты оставить:
* `'first'` — оставляет первое вхождение, остальные удаляет.
* `'last'` — оставляет последнее вхождение, остальные удаляет.
* `False` — удаляет все повторяющиеся строки полностью.


* `inplace` (`False` по умолчанию) — изменять `DataFrame` на месте или вернуть новый. **Устарело с версии 3.1.0** (будет удалено в pandas 4.0 по PDEP-8).
* `ignore_index` (`False` по умолчанию) — при `True` задаёт результирующему индексу метки `0, 1, ..., n - 1`.

---

## Примеры и работа с индексом

```python
# Проверка дубликатов по одному столбцу
df.drop_duplicates(subset=["brand"])
#      brand style  rating
# 0  Yum Yum   cup     4.0
# 2  Indomie   cup     3.5

# По нескольким столбцам с сохранением последнего вхождения
df.drop_duplicates(subset=["brand", "style"], keep="last")
#      brand style  rating
# 1  Yum Yum   cup     4.0
# 2  Indomie   cup     3.5
# 4  Indomie  pack     5.0

# Удаление строк с повторяющимися метками индекса
indexed = df.set_index("brand")
indexed[~indexed.index.duplicated(keep="first")]
#          style  rating
# brand
# Yum Yum    cup     4.0
# Indomie    cup     3.5

```
# `pandas.DataFrame.dropna` 

Удаляет строки или столбцы с пропущенными значениями (`NA` / `NaN` / `NaT`). Все параметры после `axis` — только именованные (`*`).

```python
import numpy as np
import pandas as pd

df = pd.DataFrame(
    {
        "name": ["Alfred", "Batman", "Catwoman"],
        "toy": [np.nan, "Batmobile", "Bullwhip"],
        "born": [pd.NaT, pd.Timestamp("1940-04-25"), pd.NaT],
    }
)

df.dropna()
#      name        toy       born
# 1  Batman  Batmobile 1940-04-25

```

---

## Параметры `DataFrame.dropna`

* `axis` (`0` по умолчанию) — `0` или `'index'` (удалять строки с пропусками), `1` или `'columns'` (удалять столбцы с пропусками). Допускается только одна ось.
* `how` (`'any'` по умолчанию) — `'any'` (удалить, если есть хотя бы один пропуск) или `'all'` (удалить, если пропущены все значения вдоль оси).
* `thresh` (`int`, опционально) — минимальное число **непропущенных** (`non-NA`) значений для сохранения строки/столбца. Несовместим с `how`.
* `subset` (`None` по умолчанию) — метка или итерируемый объект меток вдоль **другой** оси, по которым проверяются пропуски (например, список столбцов при `axis=0`).
* `inplace` (`False` по умолчанию) — изменять объект на месте или вернуть новый. **Устарело с версии 3.1.0** (будет удалено в pandas 4.0 по PDEP-8).
* `ignore_index` (`False` по умолчанию, добавлен в `2.0.0`) — при `True` перенумеровывает результирующую ось как `0, 1, ..., n - 1`.

---

## Примеры использования

```python
# Удалить столбцы, где есть хотя бы одно пропущенное значение
df.dropna(axis="columns")
#        name
# 0    Alfred
# 1    Batman
# 2  Catwoman

# Оставить строки с минимум 2 непустыми значениями
df.dropna(thresh=2)
#        name        toy       born
# 1    Batman  Batmobile 1940-04-25
# 2  Catwoman   Bullwhip        NaT

# Проверять пропуски только по выбранным столбцам
df.dropna(subset=["name", "toy"])
#        name        toy       born
# 1    Batman  Batmobile 1940-04-25
# 2  Catwoman   Bullwhip        NaT

```
# `pandas.DataFrame.fillna`

Заполняет пропущенные значения (`NA` / `NaN`) указанным значением или объектом выравнивания. Параметры после `value` — только именованные (`*`).

```python
import numpy as np
import pandas as pd

df = pd.DataFrame(
    [
        [np.nan, 2, np.nan, 0],
        [3, 4, np.nan, 1],
        [np.nan, np.nan, np.nan, np.nan],
        [np.nan, 3, np.nan, 4],
    ],
    columns=list("ABCD"),
)

df.fillna(0)
#      A    B    C    D
# 0  0.0  2.0  0.0  0.0
# 1  3.0  4.0  0.0  1.0
# 2  0.0  0.0  0.0  0.0
# 3  0.0  3.0  0.0  4.0

```

---

## Параметры `DataFrame.fillna`

* `value` — скаляр, `dict`, `Series` или `DataFrame` для заполнения пропусков. Не может быть списком (`list`). Для `dict`/`Series` в `DataFrame` ключи/индекс задают значение для соответствующего столбца (столбцы вне словаря/ряда не заполняются). Для `DataFrame` подстановка идёт по совпадающим именам столбцов и индексов. При `value=None` для типов без `object` подставляется значение `NA` соответствующего типа данных.
* `axis` (`None` по умолчанию) — для `DataFrame` принимает `0` / `'index'` или `1` / `'columns'`; для `Series` не используется (по умолчанию `0`).
* `inplace` (`False` по умолчанию) — при `True` изменяет объект на месте, затрагивая связанные представления (например, срезы-представления столбцов без копирования).
* `limit` (`None` по умолчанию) — максимальное число заполняемых пропусков вдоль оси; если задано, должно быть больше `0`.

---

## Примеры использования

```python
# Заполнение разных значений по столбцам через словарь
values = {"A": 0, "B": 1, "C": 2, "D": 3}
df.fillna(value=values)
#      A    B    C    D
# 0  0.0  2.0  2.0  0.0
# 1  3.0  4.0  2.0  1.0
# 2  0.0  1.0  2.0  3.0
# 3  0.0  3.0  2.0  4.0

# Ограничение числа заполняемых пропусков через limit
df.fillna(value=values, limit=1)
#      A    B    C    D
# 0  0.0  2.0  2.0  0.0
# 1  3.0  4.0  NaN  1.0
# 2  NaN  1.0  NaN  3.0
# 3  NaN  3.0  NaN  4.0

# Выравнивание по другому DataFrame (столбец D отсутствует в df2 и не меняется)
df2 = pd.DataFrame(np.zeros((4, 4)), columns=list("ABCE"))
df.fillna(df2)
#      A    B    C    D
# 0  0.0  2.0  0.0  0.0
# 1  3.0  4.0  0.0  1.0
# 2  0.0  0.0  0.0  NaN
# 3  0.0  3.0  0.0  4.0

```
# `pandas.api.extensions.ExtensionArray.isna` 

Возвращает одномерный булев массив той же длины, где `True` отмечает пропущенные значения (`NA` / `NaN`), а `False` — непропущенные.

```python
import numpy as np
import pandas as pd

arr = pd.array([1, 2, np.nan, np.nan])
arr.isna()
# array([False, False,  True,  True])

```

---

## Возвращаемое значение и требования к реализации

* **Тип возврата:** обычно возвращает `numpy.ndarray` (`bool`). В особых случаях (например, для `SparseArray`, где разворачивание в плотный `ndarray` дорого по памяти/времени) допускается возврат `ExtensionArray`.
* **Контракт при возврате `ExtensionArray`:** такой булев массив должен задавать `_is_boolean = True` и реализовывать методы `_reduce()`, `_accumulate()`, `any`, `all`, `sum` и `__invert__` (`~`).

---

## Связанные методы `ExtensionArray`

* `ExtensionArray.dropna()` — возвращает `ExtensionArray` без пропущенных значений.
* `ExtensionArray.fillna(...)` — заполняет пропущенные значения указанным способом.

# `pandas.Series.isin` 

Проверяет, входит ли каждый элемент `Series` в переданную последовательность значений `values` (сравнение точное). Возвращает булев `Series` той же длины с `True` при совпадении и `False` в остальных случаях.

```python
import pandas as pd

s = pd.Series(["llama", "cow", "llama", "beetle", "llama", "hippo"], name="animal")

s.isin(["cow", "llama"])
# 0     True
# 1     True
# 2     True
# 3    False
# 4     True
# 5    False
# Name: animal, dtype: bool

```

---

## Параметр `Series.isin` и исключения

* `values` (`set` или последовательность / list-like) — набор допустимых значений для проверки.
* **Ошибка `TypeError`:** передача одной строки напрямую в `s.isin("llama")` вызывает `TypeError` — для проверки одной строки оберните её в список: `["llama"]`.

---

## Важные особенности и примеры

* **Инверсия маски:** для отрицания используется побитовый оператор `~` (`~s.isin(...)`).
* **Строгое соответствие типов:** строки и числа не считаются равными (`1` не совпадает с `"1"`, а `1.1` — с `"1.1"`).

```python
# Инверсия результата
~s.isin(["cow", "llama"])
# 0    False
# 1    False
# 2    False
# 3     True
# 4    False
# 5     True
# Name: animal, dtype: bool

# Проверка одного строкового значения через список из одного элемента
s.isin(["llama"])
# 0     True
# 1    False
# 2     True
# 3    False
# 4     True
# 5    False
# Name: animal, dtype: bool

# Числа и строки не совпадают
pd.Series([1]).isin(["1"])
# 0    False
# dtype: bool

pd.Series([1.1]).isin(["1.1"])
# 0    False
# dtype: bool

```

# `pandas.Index.isin`

Возвращает одномерный булев массив `np.ndarray[bool]` той же длины, что и индекс, где `True` означает вхождение элемента индекса в `values`.

```python
import pandas as pd

idx = pd.Index([1, 2, 3])
idx.isin([1, 4])
# array([ True, False, False])

```

---

## Параметры и работа с `MultiIndex`

* `values` (`set` или последовательность / list-like) — искомые значения.
* `level` (`str` или `int`, опционально) — имя или позиция уровня для `MultiIndex`:
* Если имя уникально для одного уровня, используется этот уровень; иначе задаётся числовой индекс позиции уровня.
* Для `MultiIndex` нужно либо передать `level`, либо задать `values` как последовательность кортежей длины, равной числу уровней — иначе возникает `ValueError`.



---

## Примеры с `MultiIndex`

```python
midx = pd.MultiIndex.from_arrays(
    [[1, 2, 3], ["red", "blue", "green"]],
    names=["number", "color"],
)

# Проверка по конкретному уровню
midx.isin(["red", "orange", "yellow"], level="color")
# array([ True, False, False])

# Проверка по всем уровням через список кортежей
midx.isin([(1, "red"), (3, "red")])
# array([ True, False, False])

```
