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



