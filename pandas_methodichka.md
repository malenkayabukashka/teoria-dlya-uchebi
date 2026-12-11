# Pandas: практическая методичка по анализу и обработке данных

> Последовательный справочник: от устройства таблиц и загрузки данных до очистки, анализа, объединения, временных рядов и оптимизации. Примеры рассчитаны на Python 3 и современный pandas. Сигнатуры показывают основные аргументы, а не все редкие параметры.

## Оглавление

1. [Как работать с методичкой и базовый рабочий процесс](#1-как-работать-с-методичкой-и-базовый-рабочий-процесс)
2. [Быстрый старт и структуры данных](#2-быстрый-старт-и-структуры-данных)
3. [Загрузка, сохранение и форматы файлов](#3-загрузка-сохранение-и-форматы-файлов)
4. [Индексы, выборка и фильтрация](#4-индексы-выборка-и-фильтрация)
5. [Преобразование, сортировка и создание признаков](#5-преобразование-сортировка-и-создание-признаков)
6. [Пропуски, дубликаты и качество данных](#6-пропуски-дубликаты-и-качество-данных)
7. [Описательная статистика и группировки](#7-описательная-статистика-и-группировки)
8. [Объединение таблиц и сравнение](#8-объединение-таблиц-и-сравнение)
9. [Изменение формы таблицы и категориальные данные](#9-изменение-формы-таблицы-и-категориальные-данные)
10. [Даты и временные ряды](#10-даты-и-временные-ряды)
11. [Случайные данные и выборки: NumPy + pandas](#11-случайные-данные-и-выборки-numpy--pandas)
12. [Производительность, память и надёжность](#12-производительность-память-и-надёжность)
13. [Настройки среды: pandas, IPython и Jupyter](#13-настройки-среды-pandas-ipython-и-jupyter)
14. [Шпаргалка: шаблоны самых частых операций](#14-шпаргалка-шаблоны-самых-частых-операций)
15. [Полный справочный материал из исходного файла](#15-полный-справочный-материал-из-исходного-файла)

---

## 1. Как работать с методичкой и базовый рабочий процесс

Pandas — библиотека для табличных и временных данных. Типичный аналитический процесс выглядит так:

1. **Прочитать** данные (`read_csv`, `read_excel`, `read_parquet`, ...).
2. **Осмотреть** структуру (`head`, `sample`, `shape`, `columns`, `dtypes`, `info`, `describe`).
3. **Проверить качество** (`isna`, `duplicated`, диапазоны значений, уникальность ключей).
4. **Очистить и привести типы** (`dropna`, `fillna`, `astype`, `to_numeric`, `to_datetime`, `rename`).
5. **Выбрать и преобразовать** строки/столбцы (`loc`, `iloc`, булевы маски, `assign`, `map`, `replace`, `apply`).
6. **Агрегировать и объединить** (`groupby`, `agg`, `merge`, `join`, `concat`).
7. **Проверить результат** (число строк, дубликаты, пропуски, контрольные суммы).
8. **Сохранить** (`to_csv`, `to_excel`, `to_parquet`).

### Условные обозначения сигнатур

- `обязательный` — аргумент, который обычно нужно передать.
- `None` — значение по умолчанию или отсутствие настройки.
- `...` — сокращение списка аргументов.
- `inplace` в большинстве современных сценариев лучше не использовать: присваивайте результат обратно (`df = df.dropna(...)`). Это делает преобразования понятнее и хорошо сочетается с Copy-on-Write.
- Методы обычно **возвращают новый объект**, если явно не сказано обратное.

### Минимальный шаблон проекта

```python
import numpy as np
import pandas as pd

# 1. Загрузка
raw = pd.read_csv("data.csv")

# 2. Осмотр
print(raw.shape)
raw.info()
print(raw.head())

# 3. Подготовка
clean = (
    raw
    .rename(columns={"Customer ID": "customer_id"})
    .drop_duplicates()
    .assign(amount=lambda x: pd.to_numeric(x["amount"], errors="coerce"))
)

# 4. Контроль
assert clean.columns.is_unique
print(clean.isna().sum())

# 5. Анализ
report = clean.groupby("customer_id", as_index=False).agg(
    total_amount=("amount", "sum"),
    orders=("amount", "size"),
)

# 6. Экспорт
report.to_csv("report.csv", index=False)
```

---

## 2. Быстрый старт и структуры данных

### Импорт и базовые понятия

```python
import numpy as np
import pandas as pd
```

- **`Series`** — одномерная последовательность значений с индексом.
- **`DataFrame`** — таблица: строки, столбцы и два набора меток.
- **`Index`** — объект меток оси. Индекс может быть неуникальным, но уникальный индекс обычно упрощает анализ и объединения.
- **`dtype`** — тип данных столбца. Часто встречаются `int64`, `float64`, `bool`, `object`, `string`, `category`, `datetime64[...]`.

### Создание Series

```python
pd.Series(data=None, index=None, dtype=None, name=None)
```

`data` может быть списком, NumPy-массивом, словарём или скаляром. Если задать индекс, pandas сопоставляет значения по меткам; несовпадающие метки дают пропуски.

```python
s = pd.Series([10, 20, 30], index=["a", "b", "c"], name="sales")
s = pd.Series({"a": 10, "b": 20})
s = pd.Series(0, index=["x", "y", "z"])
```

Полезные свойства и методы: `s.index`, `s.array`, `s.to_numpy()`, `s.dtype`, `s.name`, `s.rename("new_name")`, `s.get(key, default)`, `s.value_counts()`, `s.describe()`.

### Создание DataFrame

```python
pd.DataFrame(data=None, index=None, columns=None, dtype=None)
```

```python
df = pd.DataFrame({"name": ["Ann", "Bob"], "age": [25, 31]})
df = pd.DataFrame([[1, 2], [3, 4]], columns=["A", "B"])
df = pd.DataFrame([{"a": 1}, {"a": 2, "b": 3}])
```

### Быстро осмотреть таблицу

| Задача | Шаблон | Что показывает |
|---|---|---|
| Размер | `df.shape` | `(строки, столбцы)` |
| Первые/последние строки | `df.head(n=5)`, `df.tail(n=5)` | Фрагмент таблицы |
| Случайные строки | `df.sample(n=5, random_state=42)` | Случайную выборку |
| Названия столбцов | `df.columns` | Метки столбцов |
| Индекс | `df.index` | Метки строк |
| Типы | `df.dtypes` | Тип каждого столбца |
| Сводка | `df.info(verbose=None, memory_usage="deep")` | Типы, заполненность, память |
| Статистика | `df.describe(include="all")` | Описательные показатели |
| Число уникальных значений | `df.nunique(dropna=True)` | Уникальность по столбцам |

### Столбцы: добавить, изменить, удалить

```python
df["total"] = df["price"] * df["quantity"]
df["is_large"] = df["total"] > 1000
df = df.assign(vat=lambda x: x["total"] * 0.2)
df = df.drop(columns=["is_large"])
value = df.pop("total")            # удалить и вернуть Series
df.insert(loc=1, column="flag", value=True)
```

`assign()` удобен в цепочках: он возвращает новый DataFrame и позволяет ссылаться на ранее созданные в этой же цепочке столбцы.

### Индексное выравнивание — ключевая идея pandas

Арифметика между `Series`/`DataFrame` обычно сопоставляет значения **по меткам**, а не по физическим позициям. Несовпадающие метки образуют объединение индексов и могут дать `NaN`. Если требуется позиционная арифметика, явно используйте NumPy-массивы (`.to_numpy()`) и убедитесь, что порядок строк совпадает.

---

## 3. Загрузка, сохранение и форматы файлов

### CSV: чтение

```python
pd.read_csv(
    filepath_or_buffer,
    sep=",", header="infer", names=None, index_col=None,
    usecols=None, dtype=None, parse_dates=None,
    na_values=None, encoding="utf-8", nrows=None,
    skiprows=None, skipfooter=0, chunksize=None,
    engine="c", on_bad_lines="error"
)
```

Самые полезные параметры:

- `filepath_or_buffer` — путь, файловый объект или URL.
- `sep` — разделитель (`","`, `";"`, `"\\t"`).
- `header` — строка заголовка; `None`, если заголовка нет.
- `names` — собственные имена столбцов.
- `usecols` — прочитать только нужные столбцы.
- `dtype` — заранее задать типы, например `{"price": "float64"}`.
- `parse_dates` и `date_format` — распознать даты при чтении.
- `na_values` — дополнительные маркеры пропусков.
- `encoding` — кодировка, например `"utf-8"` или `"cp1251"`.
- `nrows` — прочитать первые N строк.
- `skiprows`, `skipfooter` — пропуск строк; для `skipfooter` часто нужен `engine="python"`.
- `chunksize` — читать файл порциями, возвращает `TextFileReader`.
- `on_bad_lines` — что делать с некорректными строками (`"error"`, `"warn"`, `"skip"`).

```python
df = pd.read_csv("data.csv", sep=";", encoding="utf-8", usecols=["id", "date", "amount"])
df = pd.read_csv("data.csv", dtype={"id": "string", "amount": "float64"})
df = pd.read_csv("data.csv", parse_dates=["date"], date_format={"date": "%d.%m.%Y"})
```

**Большой файл:**

```python
reader = pd.read_csv("huge.csv", chunksize=100_000)
parts = []
for chunk in reader:
    parts.append(chunk.groupby("category")["amount"].sum())
result = pd.concat(parts).groupby(level=0).sum()
```

### CSV: запись

```python
df.to_csv(
    path_or_buf, sep=",", na_rep="", columns=None,
    header=True, index=True, index_label=None,
    mode="w", encoding="utf-8", compression="infer",
    float_format=None, date_format=None
)
```

```python
df.to_csv("result.csv", index=False, encoding="utf-8")
df.to_csv("result_semicolon.csv", sep=";", index=False, decimal=",")
```

По умолчанию индекс записывается (`index=True`), поэтому для обычной выгрузки таблицы часто указывают `index=False`. `to_csv()` не создаёт родительские папки автоматически.

### Другие форматы — краткие шаблоны

```python
pd.read_excel("data.xlsx", sheet_name=0, header=0)
df.to_excel("result.xlsx", sheet_name="Report", index=False)
pd.read_parquet("data.parquet", columns=None)
df.to_parquet("result.parquet", index=False)
pd.read_json("data.json", orient="records")
df.to_json("result.json", orient="records")
pd.read_sql("SELECT * FROM table_name", con=connection)
df.to_sql("table_name", con=connection, if_exists="replace", index=False)
```

Поддержка конкретных форматов и параметров зависит от установленных дополнительных библиотек (`openpyxl`, `pyarrow`, SQL-драйверы и др.).

---

## 4. Индексы, выборка и фильтрация

### `[]`, `.loc`, `.iloc`, `.at`, `.iat`

| Инструмент | Выбирает по | Пример |
|---|---|---|
| `df["col"]` | Столбцу | `df["price"]` → Series |
| `df[["a", "b"]]` | Списку столбцов | DataFrame |
| `df.loc[row_label, col_label]` | Меткам | `df.loc["r1", "price"]` |
| `df.iloc[row_pos, col_pos]` | Целым позициям | `df.iloc[0, 2]` |
| `df.at[row_label, col_label]` | Одной метке | Быстрый скалярный доступ |
| `df.iat[row_pos, col_pos]` | Одной позиции | Быстрый скалярный доступ |

```python
df.loc["row_1"]                 # строка по метке
df.loc[:, ["name", "price"]]  # столбцы по меткам
df.iloc[:5, :3]                  # первые 5 строк и 3 столбца
df.loc[df["price"] > 100, "name"]
df.at["row_1", "price"] = 150
```

В `.loc` конечная граница среза по меткам включается; в `.iloc` срез как в Python — правая граница не включается.

### Булевы маски

```python
mask = (df["age"] >= 18) & (df["city"] == "Warsaw")
filtered = df.loc[mask]
filtered = df.loc[df["price"].between(10, 100)]
filtered = df.loc[df["status"].isin(["paid", "shipped"])]
filtered = df.loc[df["name"].str.contains("ann", case=False, na=False)]
```

Для `&`, `|`, `~` обязательно ставьте скобки вокруг каждого условия. Не используйте `and`/`or` для Series.

### `query`, `where`, `mask`, `reindex`

```python
df.query("age >= 18 and city == 'Warsaw'")
df.where(df["score"] >= 0)       # неподходящие значения заменяет на NA
df.mask(df["score"] < 0)         # заменяет значения, где условие True
df.reindex(columns=["a", "b", "c"], fill_value=0)
df.reindex(index=[0, 1, 10])      # отсутствующая метка создаёт пропуск
```

`query()` удобен для читаемых условий, но не подставляйте в него недоверенный пользовательский текст. Для внешних переменных используется `@variable`.

### Индексы и MultiIndex

```python
df = df.set_index("id", drop=True, verify_integrity=True)
df = df.reset_index(drop=False)
df = df.set_index(["year", "month"])
df.loc[(2025, 3), :]
```

Индекс — не просто номер строки: он участвует в выравнивании, соединении и временной индексации. Если уникальность важна, проверяйте `df.index.is_unique` и используйте `verify_integrity=True`.

---

## 5. Преобразование, сортировка и создание признаков

### Переименование и типы

```python
df.rename(columns={"old": "new"}, index={0: "first"})
df.astype({"id": "string", "qty": "Int64"})
pd.to_numeric(df["amount"], errors="coerce", downcast=None)
df["date"] = pd.to_datetime(df["date"], format="%Y-%m-%d", errors="coerce")
```

### Применение функций

```python
df["name"] = df["name"].str.strip().str.lower()
df["amount_with_tax"] = df["amount"].map(lambda x: x * 1.2)
df["label"] = df["score"].apply(lambda x: "high" if x >= 80 else "low")
df.apply(func, axis=0)  # по столбцам; axis=1 — по строкам
```

По возможности предпочитайте векторные операции (`df["a"] + df["b"]`, `.str`, `.dt`, `np.where`) циклам и `apply(axis=1)`: обычно это быстрее и проще для проверки.

### Сортировка

```python
df.sort_values(by=["city", "amount"], ascending=[True, False], na_position="last")
df.sort_index(axis=0, ascending=True)
df.nlargest(n=10, columns="amount", keep="first")
df.nsmallest(n=5, columns="age", keep="all")
```

### Частотность и уникальность

```python
s.unique()                         # массив уникальных значений
s.nunique(dropna=True)             # количество уникальных значений
s.value_counts(normalize=False, dropna=True)
df.drop_duplicates(subset=["id"], keep="first")
df.duplicated(subset=["id"], keep=False)
```

### Разбиение на интервалы

```python
pd.cut(x, bins=5, labels=None, right=True, include_lowest=False)
pd.qcut(x, q=4, labels=None, duplicates="raise")
```

`cut` делит по заданным границам/равным интервалам; `qcut` — по квантилям. Проверяйте, не появились ли `NaN` из-за значений за пределами границ.

---

## 6. Пропуски, дубликаты и качество данных

### Найти пропуски

```python
df.isna()                  # маска пропусков
df.isna().sum()            # количество по столбцам
df.isna().mean() * 100     # процент пропусков
df.notna().sum()
```

### Удалить или заполнить пропуски

```python
df.dropna(axis=0, how="any", subset=None, thresh=None)
df.fillna(value=0)
df.fillna({"age": df["age"].median(), "city": "unknown"})
df["value"] = df["value"].ffill(limit=2)
df["value"] = df["value"].bfill()
```

Выбирайте способ заполнения исходя из смысла данных. Ноль не всегда означает отсутствие значения; для временного ряда `ffill` может быть уместен, а для независимых наблюдений — нет.

### Дубликаты

```python
df.duplicated(subset=["id"], keep="first")
df.drop_duplicates(subset=["id"], keep="last")
```

Перед удалением решите, что определяет дубликат: вся строка или бизнес-ключ (например, `customer_id + date`). Сначала полезно посмотреть `df.loc[df.duplicated(..., keep=False)]`.

### Контрольные проверки

```python
assert df.columns.is_unique
assert df["id"].notna().all()
assert df["id"].is_unique
assert df["amount"].ge(0).all()
```

`assert` подходит для внутренних проверок пайплайна; в production-коде при необходимости используйте явные исключения с понятными сообщениями.

---

## 7. Описательная статистика и группировки

### Быстрая статистика

```python
df.describe(include="all", percentiles=[0.25, 0.5, 0.75])
s.mean(); s.median(); s.std(); s.min(); s.max()
s.mode(dropna=True)
s.value_counts(normalize=True)
```

### `groupby`: разделить → применить → объединить

```python
df.groupby(
    by="category", axis=0, level=None, as_index=True,
    sort=True, group_keys=True, observed=True, dropna=True
)
```

Обычный шаблон:

```python
summary = (
    df.groupby("category", as_index=False)
      .agg(
          rows=("id", "size"),
          unique_users=("user_id", "nunique"),
          total=("amount", "sum"),
          average=("amount", "mean"),
      )
)
```

- `size` считает строки группы, включая пропуски в столбцах данных.
- `count` считает непустые значения конкретного столбца.
- `agg` возвращает агрегаты; именованная агрегация задаёт удобные имена.
- `transform` возвращает результат той же длины, что исходная таблица.
- `filter` оставляет целые группы, удовлетворяющие условию.
- `apply` гибкий, но часто медленнее специализированных методов.

```python
df["category_mean"] = df.groupby("category")["amount"].transform("mean")
```

---

## 8. Объединение таблиц и сравнение

### `concat`: склеить объекты

```python
pd.concat(objs, axis=0, join="outer", ignore_index=False,
          keys=None, verify_integrity=False, sort=False)
```

```python
all_rows = pd.concat([jan, feb, mar], ignore_index=True)
side_by_side = pd.concat([left, right], axis=1, join="inner")
```

### `merge`: SQL-подобное соединение по ключам

```python
pd.merge(left, right, how="inner", on=None, left_on=None, right_on=None,
         left_index=False, right_index=False, suffixes=("_x", "_y"),
         indicator=False, validate=None)
```

- `inner` — только совпавшие ключи.
- `left` — все строки слева.
- `right` — все строки справа.
- `outer` — все ключи с обеих сторон.
- `cross` — декартово произведение.

```python
result = left.merge(
    right, how="left", on="customer_id",
    validate="many_to_one", indicator=True,
    suffixes=("_orders", "_customers")
)
```

Проверяйте кардинальность ключей: дубликаты на обеих сторонах могут неожиданно умножить число строк. `validate` помогает поймать ошибку связи. `indicator=True` добавляет источник строки (`left_only`, `right_only`, `both`).

### `join`, `combine_first`, `merge_asof`

```python
df.join(other, how="left", on=None, lsuffix="", rsuffix="")
df.combine_first(other)
pd.merge_asof(left, right, on="time", by=None, direction="backward", tolerance=None)
pd.merge_ordered(left, right, on="date", fill_method=None)
df.compare(other, align_axis=1, keep_shape=False, keep_equal=False)
```

`merge_asof` полезен для поиска ближайшего предыдущего/следующего события по времени; входные ключи обычно должны быть отсортированы.

---

## 9. Изменение формы таблицы и категориальные данные

### Широкий и длинный формат

```python
df.pivot(index="date", columns="metric", values="value")
df.pivot_table(index="date", columns="metric", values="value", aggfunc="mean", fill_value=0)
df.melt(id_vars=["id"], value_vars=["jan", "feb"], var_name="month", value_name="sales")
pd.wide_to_long(df, stubnames=["value"], i="id", j="year", sep="_", suffix=r"\d+")
df.stack()
df.unstack()
```

`pivot` требует уникальности комбинации ключей; `pivot_table` агрегирует повторяющиеся комбинации.

### Прочие полезные преобразования

```python
pd.get_dummies(df["category"], prefix="category", dummy_na=False)
pd.from_dummies(dummy_df, sep="_")
df.explode("items", ignore_index=True)
pd.crosstab(df["group"], df["status"], normalize="index")
pd.factorize(df["category"], sort=False)
```

### Категориальный тип

```python
df["grade"] = df["grade"].astype("category")
from pandas.api.types import CategoricalDtype
order = CategoricalDtype(["low", "medium", "high"], ordered=True)
df["grade"] = df["grade"].astype(order)
df["grade"].cat.categories
df["grade"].cat.codes
df["grade"].cat.reorder_categories(["low", "medium", "high"], ordered=True)
```

Категории экономят память при небольшом числе повторяющихся значений и позволяют задать логический порядок. Не путайте код категории (`.cat.codes`) с исходным значением.

---

## 10. Даты и временные ряды

### Преобразование дат

```python
pd.to_datetime(arg, errors="raise", dayfirst=False, yearfirst=False,
               utc=False, format=None, unit=None, origin="unix")
```

```python
df["date"] = pd.to_datetime(df["date"], format="%d.%m.%Y", errors="coerce")
df["year"] = df["date"].dt.year
df["weekday"] = df["date"].dt.day_name()
```

### Создание временного индекса

```python
pd.date_range(start=None, end=None, periods=None, freq="D", tz=None)
pd.bdate_range(start=None, end=None, periods=None, freq="B", weekmask="Mon Tue Wed Thu Fri", holidays=None)
```

### Частоты, сдвиги и интервалы

Частые псевдонимы: `D` — день, `B` — рабочий день, `W` — неделя, `MS`/`ME` — начало/конец месяца, `QS`/`QE` — квартал, `YS`/`YE` — год, `h` — час, `min` — минута, `s` — секунда. Для календарных сдвигов используйте `DateOffset`; для фиксированной длительности — `Timedelta`.

```python
ts.shift(periods=1, freq=None)
ts.asfreq(freq="D", method=None)
ts.resample(rule="D", closed=None, label=None, origin="start_day").mean()
pd.Period("2025-03", freq="M")
pd.period_range(start="2025-01", periods=12, freq="M")
```

### Часовые пояса

```python
ts.dt.tz_localize("Europe/Warsaw", ambiguous="raise", nonexistent="raise")
ts.dt.tz_convert("UTC")
```

`tz_localize` назначает часовой пояс наивному времени; `tz_convert` переводит уже timezone-aware значения. Переходы на летнее/зимнее время требуют отдельного внимания.

---

## 11. Случайные данные и выборки: NumPy + pandas

### Современный генератор случайных чисел

Предпочтительный интерфейс NumPy — `Generator`, создаваемый через `np.random.default_rng(seed)`. Он изолирован от глобального состояния случайных чисел.

```python
rng = np.random.default_rng(seed=None)
```

### `Generator.integers` — современная замена `np.random.randint`

```python
Generator.integers(low, high=None, size=None, dtype=np.int64, endpoint=False)
```

- `low` — нижняя граница включительно.
- `high` — верхняя граница; по умолчанию `low` становится верхней границей, а нижняя равна нулю.
- `size` — форма результата: `10`, `(3, 4)` или `None`.
- `dtype` — целочисленный тип.
- `endpoint=False` — верхняя граница не включается; `True` включает её.

```python
rng = np.random.default_rng(42)
rng.integers(0, 10, size=5)          # пять чисел 0..9
rng.integers(1, 7, size=(3, 4))      # матрица 3x4, значения 1..6
rng.integers(1, 6, size=5, endpoint=True)  # 1..6 включительно
```

Исторический интерфейс:

```python
np.random.randint(low, high=None, size=None, dtype=int)
```

В нём верхняя граница `high` не включается. Для нового кода используйте `rng.integers(...)`.

### Другие методы Generator

```python
rng.random(size=None)                         # равномерно [0, 1)
rng.uniform(low=0.0, high=1.0, size=None)
rng.normal(loc=0.0, scale=1.0, size=None)
rng.choice(a, size=None, replace=True, p=None)
rng.permutation(x)                            # новая перестановка
rng.shuffle(x)                                # перемешивает на месте
```

### Выборка из DataFrame

```python
df.sample(n=None, frac=None, replace=False, weights=None,
          random_state=None, axis=0, ignore_index=False)
```

```python
sample = df.sample(n=100, random_state=42)
small = df.sample(frac=0.1, random_state=42)
weighted = df.sample(n=50, weights="probability", random_state=42)
```

---

## 12. Производительность, память и надёжность

### Правила производительности

1. Используйте векторные операции вместо циклов по строкам.
2. Читайте только нужные столбцы (`usecols`) и строки (`nrows`/`chunksize`).
3. Задавайте типы при чтении, если они известны.
4. Используйте `category` для повторяющихся категориальных строк, nullable-типы (`Int64`, `string`, `boolean`) — когда важны пропуски.
5. Избегайте `iterrows()` для вычислений; если обход неизбежен, рассмотрите `itertuples()`.
6. Не делайте многократный `concat` внутри цикла — накопите части в списке и склейте один раз.
7. Для больших файлов обрабатывайте данные порциями.

### Итерация

```python
for index, row in df.iterrows():
    ...
for row in df.itertuples(index=True, name="Row"):
    ...
```

`iterrows()` создаёт Series на каждую строку и может менять представление типов; `itertuples()` обычно быстрее и лучше сохраняет типы.

### Память

```python
df.info(memory_usage="deep")
df.memory_usage(index=True, deep=True)
df["category"] = df["category"].astype("category")
```

### Copy-on-Write и присваивание

В современных версиях pandas действует модель Copy-on-Write. Избегайте цепочного присваивания вида `df[df["x"] > 0]["y"] = 1`. Используйте одно явное присваивание:

```python
df.loc[df["x"] > 0, "y"] = 1
```

### Отладочный чек-лист

- Сошлись ли `shape` и ожидаемое количество записей?
- Совпадают ли типы столбцов с ожидаемыми?
- Не появились ли новые `NaN` после преобразования/merge?
- Не размножились ли строки при `merge`?
- Уникальны ли ключи, которые должны быть уникальными?
- Не потерялся ли индекс и не записался ли он лишним столбцом?
- Корректны ли часовой пояс и границы временных интервалов?

---

## 13. Настройки среды: pandas, IPython и Jupyter

Параметры отображения управляют тем, как таблица показывается в консоли, но не изменяют сами данные.

```python
pd.set_option("display.max_rows", 100)
pd.set_option("display.max_columns", 50)
pd.set_option("display.max_colwidth", 100)
pd.set_option("display.float_format", "{:.2f}".format)
pd.reset_option("display.max_rows")

with pd.option_context("display.max_rows", 20, "display.max_columns", 10):
    display(df)
```

Команды IPython/Jupyter (`%timeit`, `%run`, `%who`, `%history`, `%%time`, `%%capture` и другие) относятся к интерактивной среде, а не к API pandas. Их справочник и материал по модулю `gc` сохранены в заключительной части исходного материала.

---

## 14. Шпаргалка: шаблоны самых частых операций

| Нужно сделать | Шаблон |
|---|---|
| Прочитать CSV | `pd.read_csv(path, sep=",", encoding="utf-8")` |
| Посмотреть структуру | `df.info(); df.head(); df.shape` |
| Выбрать столбцы | `df[["a", "b"]]` |
| Выбрать строки по условию | `df.loc[(df["a"] > 0) & (df["b"].notna())]` |
| Выбрать по позициям | `df.iloc[0:10, 0:3]` |
| Добавить столбец | `df["c"] = df["a"] + df["b"]` |
| Переименовать | `df.rename(columns={"old": "new"})` |
| Изменить тип | `df.astype({"id": "string"})` |
| Преобразовать числа | `pd.to_numeric(s, errors="coerce")` |
| Преобразовать даты | `pd.to_datetime(s, errors="coerce")` |
| Посчитать пропуски | `df.isna().sum()` |
| Удалить дубликаты | `df.drop_duplicates(subset=["id"])` |
| Заполнить пропуски | `df.fillna({"x": 0})` |
| Отсортировать | `df.sort_values("x", ascending=False)` |
| Группировка | `df.groupby("g").agg(total=("x", "sum"))` |
| Соединить таблицы | `left.merge(right, on="id", how="left")` |
| Склеить таблицы | `pd.concat([df1, df2], ignore_index=True)` |
| Сводная таблица | `df.pivot_table(index="date", columns="type", values="x", aggfunc="sum")` |
| Выбрать случайные строки | `df.sample(n=10, random_state=42)` |
| Сохранить CSV | `df.to_csv(path, index=False)` |

---

## 15. Полный справочный материал из исходного файла

Ниже сохранены подробные исходные заметки и примеры. Они сгруппированы по тематическим блокам, чтобы не потерять нюансы параметров, редкие сценарии и разборы конкретных методов. В основной части выше добавлены более короткие практические шаблоны и связный порядок изучения.

### 15.1. Основные структуры, Series, DataFrame и индексация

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


### 15.2. Импорт, экспорт и имена столбцов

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


### 15.3. Даты, временные ряды, частоты и часовые пояса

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


### 15.4. Преобразование значений, сортировка, индекс и статистика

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
# `pandas.Series.value_counts`

Возвращает `Series` с частотами уникальных значений (по умолчанию по убыванию частоты, без учёта пропусков `NA`/`NaN`).

```python
import numpy as np
import pandas as pd

s = pd.Series([3, 1, 2, 3, 4, np.nan])
s.value_counts()
# 3.0    2
# 1.0    1
# 2.0    1
# 4.0    1
# Name: count, dtype: int64

```

---

## Параметры `Series.value_counts`

* `normalize` (`bool`, по умолчанию `False`) — при `True` возвращает относительные частоты (доли), деля каждое значение на сумму частот (имя результата становится `'proportion'` вместо `'count'`).
* `sort` (`bool`, по умолчанию `True`) — при `True` выполняет стабильную сортировку по частоте (начиная с `pandas 3.0.0`; ранее сортировка была нестабильной); при `False` сохраняет исходный порядок данных.
* `ascending` (`bool`, по умолчанию `False`) — при `True` сортирует по возрастанию.
* `bins` (`int`, опционально) — разбивает числовые данные на заданное число полуоткрытых интервалов (аналог `pd.cut`) и подсчитывает попадания в каждый интервал. Работает только с числовыми данными.
* `dropna` (`bool`, по умолчанию `True`) — при `False` включает в результат счётчик пропущенных значений (`NaN`).

---

## Примеры и особенности категориальных типов

* **Категориальные значения (`category`):** группы объединяются только при совпадении и набора категорий, и их порядка. Например, при подсчёте `df.dtypes.value_counts()` объекты `CategoricalDtype` с одинаковыми категориями и порядком суммируются в одну строку, а с иным набором категорий остаются отдельной группой.

```python
# Относительные частоты (доли)
s.value_counts(normalize=True)

# Разбивка на 3 интервала
s.value_counts(bins=3)

# С учётом NaN
s.value_counts(dropna=False)

# Сравнение наборов категорий у столбцов с dtype='category'
df = pd.DataFrame({"a": [1], "b": ["2"], "c": [3], "d": [3]}).astype(
    {"a": "category", "c": "category", "d": "category"}
)
df.dtypes.value_counts()

```


# `pandas.Series.describe`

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


### 15.5. Группировки, агрегации, пропуски и проверки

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

# `pandas.DataFrame.drop_duplicates`  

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


### 15.6. Конкатенация, merge/join и сравнение таблиц

# Объединение, соединение, конкатенация и сравнение (`concat`, `join`, `merge`, `compare`)  

В `pandas` для комбинирования и сравнения `Series` и `DataFrame` используется набор специализированных методов:

* `pd.concat()` — объединяет произвольное число объектов `Series` или `DataFrame` вдоль выбранной оси с настройкой объединения/пересечения осей (`join`).
* `DataFrame.join()` — объединяет объекты `DataFrame` по индексу (или по столбцу-ключу).
* `DataFrame.combine_first()` — заполняет пропуски в вызывающем объекте значениями с тех же позиций из другого объекта.
* `pd.merge()` — объединяет два объекта в стиле SQL-соединений по столбцам или индексам.
* `pd.merge_ordered()` — объединяет объекты вдоль упорядоченной оси (например, временной ряд или упорядоченные ключи).
* `pd.merge_asof()` — выполняет «приблизительное» соединение по ближайшему совпадению ключа вместо точного.
* `Series.compare()` и `DataFrame.compare()` — показывают расхождения значений между двумя объектами.

---

## `pandas.concat()` — ключевые правила и параметры

Склеивает список или словарь объектов `Series`/`DataFrame` вдоль оси `axis` (`0` / `'index'` — по строкам вниз, `1` / `'columns'` — по столбцам поперёк), создавая полную копию данных.

* **Производительность:** не вызывайте `pd.concat()` в цикле — сначала соберите объекты в список (например, через list comprehension), а затем вызовите `pd.concat(frames)` один раз.
* **Имена осей и `MultiIndex`:** при совпадении имён осей/уровней у всех входов имя сохраняется; при расхождении — сбрасывается (становится безымянным).
* `join` (`'outer'` по умолчанию) — логика выравнивания на другой оси:
* `'outer'` — объединение меток (включает все метки, заполняя отсутствующие значения `NaN`).
* `'inner'` — пересечение меток (оставляет только общие метки).
* Эффект левого соединения по индексу исходного объекта достигается через `.reindex(df1.index)`.


* `ignore_index` (`False` по умолчанию) — при `True` игнорирует исходные метки вдоль оси конкатенации и задаёт новый индекс `0, 1, ..., n - 1`.
* `sort` (`False` / зависит от версии) — управляет сортировкой меток неконкатенируемой оси при `'outer'`.

---

## Примеры `pd.concat()`

```python
import pandas as pd

df1 = pd.DataFrame(
    {
        "A": ["A0", "A1", "A2", "A3"],
        "B": ["B0", "B1", "B2", "B3"],
        "C": ["C0", "C1", "C2", "C3"],
        "D": ["D0", "D1", "D2", "D3"],
    },
    index=[0, 1, 2, 3],
)

df2 = pd.DataFrame(
    {
        "A": ["A4", "A5", "A6", "A7"],
        "B": ["B4", "B5", "B6", "B7"],
        "C": ["C4", "C5", "C6", "C7"],
        "D": ["D4", "D5", "D6", "D7"],
    },
    index=[4, 5, 6, 7],
)

df3 = pd.DataFrame(
    {
        "A": ["A8", "A9", "A10", "A11"],
        "B": ["B8", "B9", "B10", "B11"],
        "C": ["C8", "C9", "C10", "C11"],
        "D": ["D8", "D9", "D10", "D11"],
    },
    index=[8, 9, 10, 11],
)

df4 = pd.DataFrame(
    {
        "B": ["B2", "B3", "B6", "B7"],
        "D": ["D2", "D3", "D6", "D7"],
        "F": ["F2", "F3", "F6", "F7"],
    },
    index=[2, 3, 6, 7],
)

# Конкатенация по строкам (axis=0)
pd.concat([df1, df2, df3])

# Объединение по столбцам: outer (по умолчанию) vs inner
pd.concat([df1, df4], axis=1)
pd.concat([df1, df4], axis=1, join="inner")

# Левое соединение по индексу df1 через reindex
pd.concat([df1, df4], axis=1).reindex(df1.index)

# Сброс индекса на оси конкатенации
pd.concat([df1, df4], ignore_index=True, sort=False)

```
# Конкатенация `Series` и `DataFrame`, ключи и уровни (`pd.concat`)  

При вызове `pd.concat()` вместе с `DataFrame` каждый `Series` преобразуется в столбец `DataFrame` с именем из `Series.name`. Безымянные `Series` получают последовательные числовые имена (`0, 1, 2...`), а `ignore_index=True` сбрасывает имена и задаёт числовые метки на оси конкатенации.

```python
import pandas as pd

df1 = pd.DataFrame(
    {
        "A": ["A0", "A1", "A2", "A3"],
        "B": ["B0", "B1", "B2", "B3"],
        "C": ["C0", "C1", "C2", "C3"],
        "D": ["D0", "D1", "D2", "D3"],
    },
    index=[0, 1, 2, 3],
)

s1 = pd.Series(["X0", "X1", "X2", "X3"], name="X")
pd.concat([df1, s1], axis=1)
#     A   B   C   D   X
# 0  A0  B0  C0  D0  X0
# 1  A1  B1  C1  D1  X1
# 2  A2  B2  C2  D2  X2
# 3  A3  B3  C3  D3  X3

```

---

## Смешивание `Series` и `DataFrame`

* **Именованный `Series` (`axis=1`):** добавляется как столбец с именем `s.name`.
* **Безымянные `Series` (`axis=1`):** при объединении нескольких безымянных `Series` они нумеруются последовательно (`0, 1, 2...`), даже если это один и тот же объект `s2`.
* **`ignore_index=True`:** отбрасывает все имена и метки вдоль оси конкатенации, нумеруя их заново (`0, 1, ..., n - 1`).

```python
s2 = pd.Series(["_0", "_1", "_2", "_3"])
pd.concat([df1, s2, s2, s2], axis=1)
#     A   B   C   D   0   1   2
# 0  A0  B0  C0  D0  _0  _0  _0
# 1  A1  B1  C1  D1  _1  _1  _1
# 2  A2  B2  C2  D2  _2  _2  _2
# 3  A3  B3  C3  D3  _3  _3  _3

pd.concat([df1, s1], axis=1, ignore_index=True)
#     0   1   2   3   4
# 0  A0  B0  C0  D0  X0
# 1  A1  B1  C1  D1  X1
# 2  A2  B2  C2  D2  X2
# 3  A3  B3  C3  D3  X3

```

---

## Параметры `keys`, `levels` и `names` (`MultiIndex`)

* `keys` — добавляет внешний уровень в индекс (при `axis=0`) или в столбцы (при `axis=1`), формируя `MultiIndex`. При конкатенации `Series` вдоль `axis=1` `keys` задаёт имена столбцов вместо исходных имён `Series`.
* **Словарь на входе (`dict`):** ключи словаря используются как `keys`, если явно не передан другой `keys` (при явном `keys` выбираются и упорядочиваются только указанные ключи словаря).
* `levels` — задаёт явный список списков меток для уровней создаваемого `MultiIndex` (включая категории, которых нет в данных, или иной порядок категорий).
* `names` — задаёт имена уровням результирующего `MultiIndex`.

```python
df2 = pd.DataFrame(
    {
        "A": ["A4", "A5", "A6", "A7"],
        "B": ["B4", "B5", "B6", "B7"],
        "C": ["C4", "C5", "C6", "C7"],
        "D": ["D4", "D5", "D6", "D7"],
    },
    index=[4, 5, 6, 7],
)

df3 = pd.DataFrame(
    {
        "A": ["A8", "A9", "A10", "A11"],
        "B": ["B8", "B9", "B10", "B11"],
        "C": ["C8", "C9", "C10", "C11"],
        "D": ["D8", "D9", "D10", "D11"],
    },
    index=[8, 9, 10, 11],
)

pieces = {"x": df1, "y": df2, "z": df3}

# Замена имён Series при склейке в DataFrame
s3 = pd.Series([0, 1, 2, 3], name="foo")
s4 = pd.Series([0, 1, 2, 3])
s5 = pd.Series([0, 1, 4, 5])
pd.concat([s3, s4, s5], axis=1, keys=["red", "blue", "yellow"])
#    red  blue  yellow
# 0    0     0       0
# 1    1     1       1
# 2    2     2       4
# 3    3     3       5

# Словарь, явные levels и имя уровня MultiIndex
res = pd.concat(
    pieces,
    keys=["x", "y", "z"],
    levels=[["z", "y", "x", "w"]],
    names=["group_key"],
)
res.index.levels
# FrozenList([['z', 'y', 'x', 'w'], [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11]])

```
# Добавление строк и `pandas.merge()`  

Чтобы добавить `Series` как строку в `DataFrame`, его преобразуют в однострочный `DataFrame` через `.to_frame().T` и объединяют с таблицей через `pd.concat(..., ignore_index=True)`. Для соединения таблиц по ключам в стиле SQL используется `pd.merge()`.

```python
import pandas as pd

df1 = pd.DataFrame(
    {
        "A": ["A0", "A1", "A2", "A3"],
        "B": ["B0", "B1", "B2", "B3"],
        "C": ["C0", "C1", "C2", "C3"],
        "D": ["D0", "D1", "D2", "D3"],
    }
)

s2 = pd.Series(["X0", "X1", "X2", "X3"], index=["A", "B", "C", "D"])
pd.concat([df1, s2.to_frame().T], ignore_index=True)
#     A   B   C   D
# 0  A0  B0  C0  D0
# 1  A1  B1  C1  D1
# 2  A2  B2  C2  D2
# 3  A3  B3  C3  D3
# 4  X0  X1  X2  X3

```

---

## Типы соединений и параметр `how` в `pd.merge()`

* **Кардинальность связей:** `one-to-one` (уникальные ключи с обеих сторон), `many-to-one` (уникальные ключи в одной таблице и повторяющиеся в другой), `many-to-many` (повторяющиеся ключи в обеих таблицах — формируют декартово произведение для совпадающих ключей и отбрасывают исходные индексы).
* **Риск дублей ключей:** при соединении по повторяющимся ключам (особенно в `outer` или `many-to-many`) число строк может резко вырасти вплоть до переполнения памяти.
* **Объединение `Series` с `DataFrame`:** `Series` с именованным `MultiIndex` можно предварительно перевести в `DataFrame` методом `.reset_index()` и объединить по совпадающим столбцам.

| `how` | Аналог в SQL | Поведение по ключам |
| --- | --- | --- |
| `'left'` | `LEFT OUTER JOIN` | Берёт только ключи левой таблицы |
| `'right'` | `RIGHT OUTER JOIN` | Берёт только ключи правой таблицы |
| `'outer'` | `FULL OUTER JOIN` | Берёт объединение ключей обеих таблиц |
| `'inner'` | `INNER JOIN` | Берёт пересечение ключей обеих таблиц |
| `'cross'` | `CROSS JOIN` | Строит декартово произведение строк обеих таблиц |

---

## Проверка ключей (`validate`) и индикатор (`indicator`)

* `validate` — проверяет уникальность ключей объединения до выполнения операции и при нарушении выбрасывает `MergeError` (например, `'one_to_one'`, `'one_to_many'` / `'1:m'`, `'many_to_one'`, `'many_to_many'`).
* `indicator` — при `True` добавляет столбец `_merge` типа `Categorical` со значениями `'left_only'`, `'right_only'` и `'both'`; при передаче строки задаёт пользовательское имя этого столбца.

```python
left = pd.DataFrame(
    {
        "key1": ["K0", "K0", "K1", "K2"],
        "key2": ["K0", "K1", "K0", "K1"],
        "A": ["A0", "A1", "A2", "A3"],
        "B": ["B0", "B1", "B2", "B3"],
    }
)
right = pd.DataFrame(
    {
        "key1": ["K0", "K1", "K1", "K2"],
        "key2": ["K0", "K0", "K0", "K0"],
        "C": ["C0", "C1", "C2", "C3"],
        "D": ["D0", "D1", "D2", "D3"],
    }
)

# Соединение по составному ключу
pd.merge(left, right, how="left", on=["key1", "key2"])

# Индикатор источника строк
m1 = pd.DataFrame({"col1": [0, 1], "col_left": ["a", "b"]})
m2 = pd.DataFrame({"col1": [1, 2, 2], "col_right": [2, 2, 2]})
pd.merge(m1, m2, on="col1", how="outer", indicator="source_side")
#    col1 col_left  col_right source_side
# 0     0        a        NaN   left_only
# 1     1        b        2.0        both
# 2     2      NaN        2.0  right_only
# 3     2      NaN        2.0  right_only

```
# Суффиксы при `merge` и `DataFrame.join()`  

Параметр `suffixes` в `pd.merge()` задаёт кортеж или список суффиксов для различения одноимённых столбцов, не входящих в ключ соединения (по умолчанию `('_x', '_y')`). Метод `DataFrame.join()` объединяет `DataFrame` по индексу (по умолчанию `how='left'`) или сопоставляет столбцы вызывающего объекта с индексом переданного `DataFrame` через `on`.

```python
import pandas as pd

left = pd.DataFrame({"k": ["K0", "K1", "K2"], "v": [1, 2, 3]})
right = pd.DataFrame({"k": ["K0", "K0", "K3"], "v": [4, 5, 6]})

pd.merge(left, right, on="k", suffixes=("_l", "_r"))
#     k  v_l  v_r
# 0  K0    1    4
# 1  K0    1    5

```

---

## `DataFrame.join()` — ключи, `how` и `MultiIndex`

* **По индексу:** `left.join(right, how=...)` соединяет по индексу (`how='left'` по умолчанию; поддерживаются `'outer'`, `'inner'`, `'right'`).
* **По столбцам вызывающего объекта (`on`):** `left.join(right, on="key")` сопоставляет столбец (или список столбцов `on=["key1", "key2"]`) левого `DataFrame` с индексом (или `MultiIndex`) правого `DataFrame`. Эквивалентно `pd.merge(left, right, left_on="key", right_index=True, how="left", sort=False)`.
* **Обычный индекс + `MultiIndex`:** `Index` левого объекта с именем уровня `MultiIndex` правого объекта сопоставляется по этому уровню автоматически.
* **Два `MultiIndex`:** если `MultiIndex` правого объекта полностью используется и является подмножеством уровней левого, работает `left.join(right, on=[...], how=...)`; при разных наборах уровней удобно сделать `.reset_index()`, выполнить `pd.merge(..., on=...)` и вернуть индекс через `.set_index(...)`.

---

## Примеры `DataFrame.join()` и работы с индексами

```python
left_idx = pd.DataFrame(
    {"A": ["A0", "A1", "A2"], "B": ["B0", "B1", "B2"]},
    index=["K0", "K1", "K2"],
)
right_idx = pd.DataFrame(
    {"C": ["C0", "C2", "C3"], "D": ["D0", "D2", "D3"]},
    index=["K0", "K2", "K3"],
)

# Соединение по индексу: left (по умолчанию), outer, inner
left_idx.join(right_idx)
left_idx.join(right_idx, how="outer")
left_idx.join(right_idx, how="inner")

# Выравнивание столбца left по индексу right
left_col = pd.DataFrame(
    {
        "A": ["A0", "A1", "A2", "A3"],
        "B": ["B0", "B1", "B2", "B3"],
        "key": ["K0", "K1", "K0", "K1"],
    }
)
right_k = pd.DataFrame({"C": ["C0", "C1"], "D": ["D0", "D1"]}, index=["K0", "K1"])
left_col.join(right_k, on="key")
#     A   B key   C   D
# 0  A0  B0  K0  C0  D0
# 1  A1  B1  K1  C1  D1
# 2  A2  B2  K0  C0  D0
# 3  A3  B3  K1  C1  D1

# Соединение двух MultiIndex через reset_index -> merge -> set_index
left_mi = pd.DataFrame(
    {"A": ["A0", "A1", "A2"], "B": ["B0", "B1", "B2"]},
    index=pd.MultiIndex.from_tuples([("K0", "X0"), ("K0", "X1"), ("K1", "X2")], names=["key", "X"]),
)
right_mi = pd.DataFrame(
    {"C": ["C0", "C1", "C2", "C3"], "D": ["D0", "D1", "D2", "D3"]},
    index=pd.MultiIndex.from_tuples([("K0", "Y0"), ("K1", "Y1"), ("K2", "Y2"), ("K2", "Y3")], names=["key", "Y"]),
)
pd.merge(left_mi.reset_index(), right_mi.reset_index(), on=["key"], how="inner").set_index(["key", "X", "Y"])
#             A   B   C   D
# key X  Y                 
# K0  X0 Y0  A0  B0  C0  D0
#     X1 Y0  A1  B1  C0  D0
# K1  X2 Y1  A2  B2  C1  D1

```
# Объединение по индексам и столбцам, `combine_first`, `merge_ordered`, `merge_asof` и `compare`  

Параметры `on`, `left_on` и `right_on` принимают строки, совпадающие как с именами столбцов, так и с именами уровней индекса — сбрасывать индекс перед соединением не требуется. Для специализированных задач объединения и сравнения используются `combine_first()`, `merge_ordered()`, `merge_asof()` и `compare()`.

```python
import pandas as pd

left_index = pd.Index(["K0", "K0", "K1", "K2"], name="key1")
left = pd.DataFrame(
    {
        "A": ["A0", "A1", "A2", "A3"],
        "B": ["B0", "B1", "B2", "B3"],
        "key2": ["K0", "K1", "K0", "K1"],
    },
    index=left_index,
)

right_index = pd.Index(["K0", "K1", "K2", "K2"], name="key1")
right = pd.DataFrame(
    {
        "C": ["C0", "C1", "C2", "C3"],
        "D": ["D0", "D1", "D2", "D3"],
        "key2": ["K0", "K0", "K0", "K1"],
    },
    index=right_index,
)

left.merge(right, on=["key1", "key2"])
#        A   B key2   C   D
# key1                     
# K0    A0  B0   K0  C0  D0
# K1    A2  B2   K0  C1  D1
# K2    A3  B3   K1  C3  D3

```

---

## Соединение по индексам, уровням и списку `DataFrame`

* **Сохранение уровня индекса:** если имя в `on` / `left_on` / `right_on` совпадает с именем уровня индекса в обоих объектах, этот уровень остаётся в индексе результата.
* **Неиспользованные уровни `MultiIndex`:** при соединении лишь по части уровней `MultiIndex` остальные уровни отбрасываются; чтобы их сохранить, заранее переведите нужные уровни в столбцы через `.reset_index(level=...)`.
* **Объединение нескольких `DataFrame` через `.join()`:** в `df.join([df_a, df_b])` можно передать список или кортеж `DataFrame` для последовательного соединения по индексам.

```python
right2 = pd.DataFrame({"v": [7, 8, 9]}, index=["K1", "K1", "K2"])
left.join([right, right2])

```

---

## `DataFrame.combine_first()`, `merge_ordered()` и `merge_asof()`

* **`DataFrame.combine_first(other)`:** заполняет пропуски (`NaN`) в вызывающем `DataFrame` непропущенными значениями из `other` с тех же позиций (по индексу и столбцам).
* **`pd.merge_ordered(left, right, ...)`:** объединяет упорядоченные данные (например, числовые или временные ряды) с поддержкой заполнения пропусков (`fill_method`, например `'ffill'`) и группировки по столбцу (`left_by` / `right_by`).
* **`pd.merge_asof(left, right, on=..., by=..., ...)`:** работает как упорядоченный левый join по ближайшему ключу: для каждой строки левой таблицы берётся последняя строка правой таблицы с ключом `on` меньше или равным ключу левой строки (обе таблицы должны быть отсортированы по ключу). Поддерживает группировку через `by`, ограничение окна поиска через `tolerance` (например, `pd.Timedelta("2ms")`) и запрет точных совпадений по ключу `on` через `allow_exact_matches=False`.

```python
import numpy as np

# Заполнение пропусков из другого DataFrame
df_na_1 = pd.DataFrame([[np.nan, 3.0, 5.0], [-4.6, np.nan, np.nan], [np.nan, 7.0, np.nan]])
df_na_2 = pd.DataFrame([[-42.6, np.nan, -8.2], [-5.0, 1.6, 4]], index=[1, 2])
df_na_1.combine_first(df_na_2)
#      0    1    2
# 0  NaN  3.0  5.0
# 1 -4.6  NaN -8.2
# 2 -5.0  7.0  4.0

# Соединение упорядоченных данных с fill_method и left_by
ord_left = pd.DataFrame({"k": ["K0", "K1", "K1", "K2"], "lv": [1, 2, 3, 4], "s": ["a", "b", "c", "d"]})
ord_right = pd.DataFrame({"k": ["K1", "K2", "K4"], "rv": [1, 2, 3]})
pd.merge_ordered(ord_left, ord_right, fill_method="ffill", left_by="s")

# Поиск ближайшего ключа по времени с группировкой и допуском
trades = pd.DataFrame(
    {
        "time": pd.to_datetime(
            [
                "20160525 13:30:00.023",
                "20160525 13:30:00.038",
                "20160525 13:30:00.048",
            ]
        ),
        "ticker": ["MSFT", "MSFT", "GOOG"],
        "price": [51.95, 51.95, 720.77],
    }
)
quotes = pd.DataFrame(
    {
        "time": pd.to_datetime(
            [
                "20160525 13:30:00.023",
                "20160525 13:30:00.030",
                "20160525 13:30:00.048",
            ]
        ),
        "ticker": ["MSFT", "MSFT", "GOOG"],
        "bid": [51.95, 51.97, 720.50],
    }
)
pd.merge_asof(trades, quotes, on="time", by="ticker", tolerance=pd.Timedelta("2ms"))

```

---

## `Series.compare()` и `DataFrame.compare()`

Сравнивают два объекта и выводят только расхождения. По умолчанию совпадающие значения отображаются как `NaN`, полностью совпадающие строки и столбцы опускаются, а пары значений (`self` и `other`) располагаются по столбцам.

* `align_axis` (`1` / `'columns'` по умолчанию) — при `0` / `'index'` располагает `self` и `other` по строкам.
* `keep_shape` (`False` по умолчанию) — при `True` сохраняет все исходные строки и столбцы.
* `keep_equal` (`False` по умолчанию) — при `True` выводит исходные значения даже при их равенстве.

```python
df_cmp_1 = pd.DataFrame(
    {
        "col1": ["a", "a", "b", "b", "a"],
        "col2": [1.0, 2.0, 3.0, np.nan, 5.0],
        "col3": [1.0, 2.0, 3.0, 4.0, 5.0],
    }
)
df_cmp_2 = df_cmp_1.copy()
df_cmp_2.loc[0, "col1"] = "c"
df_cmp_2.loc[2, "col3"] = 4.0

df_cmp_1.compare(df_cmp_2)
#   col1       col3      
#   self other self other
# 0    a     c  NaN   NaN
# 2  NaN   NaN  3.0   4.0

df_cmp_1.compare(df_cmp_2, align_axis=0)
#         col1  col3
# 0 self     a   NaN
#   other    c   NaN
# 2 self   NaN   3.0
#   other  NaN   4.0

```


### 15.7. Pivot, reshape, категориальные преобразования и выборки

# Переформирование таблиц и сводные таблицы (`pivot`, `pivot_table`, `stack`, `unstack`)  

Методы `pivot()`, `pivot_table()`, `stack()` и `unstack()` меняют представление данных между «длинным» (record/stacked) и «широким» (wide) форматами или переносят уровни между индексом и столбцами.

```python
import pandas as pd

df = pd.DataFrame(
    {
        "value": range(12),
        "variable": ["A"] * 3 + ["B"] * 3 + ["C"] * 3 + ["D"] * 3,
        "date": pd.to_datetime(["2020-01-03", "2020-01-04", "2020-01-05"] * 4),
    }
)

df.pivot(index="date", columns="variable", values="value")
# variable    A  B  C   D
# date                   
# 2020-01-03  0  3  6   9
# 2020-01-04  1  4  7  10
# 2020-01-05  2  5  8  11

```

---

## `pivot()` и `pivot_table()`

* **`pivot(index=..., columns=..., values=...)`:** разворачивает уникальные пары `(index, columns)` без агрегации. Если не задать `values` при нескольких столбцах значений, верхний уровень столбцов образуют имена столбцов значений. При дубликатах пар `(index, columns)` выбрасывает ошибку — в таких случаях используют `pivot_table()`.
* **`pivot_table(data, values=..., index=..., columns=..., aggfunc=..., margins=...)`:** строит сводную таблицу с агрегацией (`aggfunc`, по умолчанию `'mean'`). Поддерживает списки полей/функций (создавая `MultiIndex`), `pd.Grouper` для группировки по осям (включая временные интервалы вроде `freq="ME"`) и `margins=True` для добавления строк и столбцов `All`.

```python
import numpy as np

pt_df = pd.DataFrame(
    {
        "A": ["one", "one", "two", "three"] * 6,
        "B": ["A", "B", "C"] * 8,
        "C": ["foo", "foo", "foo", "bar", "bar", "bar"] * 4,
        "D": np.arange(24, dtype=float),
        "E": np.arange(24, dtype=float) * 10,
    }
)

# Сводная таблица с несколькими функциями агрегации и итогами All
pd.pivot_table(
    pt_df,
    values="E",
    index=["B", "C"],
    columns=["A"],
    aggfunc=["sum", "mean"],
)

pd.pivot_table(
    pt_df,
    index=["A", "B"],
    columns="C",
    values=["D", "E"],
    margins=True,
    aggfunc="mean",
)

```

---

## `stack()` и `unstack()`

Работают с иерархическими индексами (`MultiIndex`), перенося уровни между осями:

* **`stack(level=...)`:** переносит уровень столбцов в самый внутренний уровень индекса строк. При обычном `Index` столбцов возвращает `Series`, при `MultiIndex` — `DataFrame`. Сохраняет порядок уровней.
* **`unstack(level=...)`:** обратная операция — переносит уровень индекса строк (по умолчанию последний) в самый внутренний уровень столбцов. Неявно сортирует задействованные уровни индекса (поэтому `unstack().stack()` даёт отсортированную копию).
* **Несколько уровней:** в `level` можно передать список имён или список номеров уровней (смешивать имена и номера в одном списке нельзя).

```python
tuples = [
    ["bar", "bar", "baz", "baz"],
    ["one", "two", "one", "two"],
]
idx = pd.MultiIndex.from_arrays(tuples, names=["first", "second"])
df_mi = pd.DataFrame({"A": [1.0, 2.0, 3.0, 4.0], "B": [5.0, 6.0, 7.0, 8.0]}, index=idx)

stacked = df_mi.stack()
stacked.unstack("second")
# second        one  two
# first                 
# bar    A      1.0  2.0
#        B      5.0  6.0
# baz    A      3.0  4.0
#        B      7.0  8.0

```
# Пропуски при `unstack`, `melt`, `wide_to_long`, dummy-кодирование, `explode`, `crosstab`, `cut` и `factorize`  

Блок охватывает обработку неполных подгрупп при `unstack()`, перевод широких таблиц в длинные (`melt`, `wide_to_long`), индикаторные признаки (`get_dummies`, `from_dummies`), разворачивание вложенных последовательностей (`explode`), таблицы сопряжённости (`crosstab`), разбивку на интервалы (`cut`) и целочисленное кодирование (`factorize`).

---

## Пропуски при `unstack()`

Если у подгрупп разный набор меток, при `unstack()` образуются пропущенные значения (по умолчанию заполняются значением по умолчанию для типа данных). Параметр `fill_value` задаёт явное значение заполнения.

```python
import numpy as np
import pandas as pd

columns = pd.MultiIndex.from_tuples(
    [("A", "cat"), ("B", "dog"), ("B", "cat"), ("A", "dog")],
    names=["exp", "animal"],
)
index = pd.MultiIndex.from_product(
    [("bar", "baz", "foo", "qux"), ("one", "two")],
    names=["first", "second"],
)
df = pd.DataFrame(np.arange(32, dtype=float).reshape(8, 4), index=index, columns=columns)
df3 = df.iloc[[0, 1, 4, 7], [1, 2]]

df3.unstack(fill_value=-1e9)

```

---

## `melt()` и `wide_to_long()`

* **`melt(id_vars=..., value_vars=..., var_name='variable', value_name='value', ignore_index=True)`:** переводит столбцы-измерения в строки с двумя столбцами (`var_name` и `value_name`), сохраняя `id_vars`. По умолчанию индекс игнорируется (`ignore_index=True`); при `ignore_index=False` исходные метки индекса сохраняются и повторяются.
* **`wide_to_long(df, stubnames, i, j, ...)`:** разворачивает широкие столбцы с общим префиксом (`stubnames`, например `["A", "B"]`) и суффиксом/идентификатором (например, годом) в длинный формат по идентификатору строк `i` и новому имени столбца/уровня `j`.

```python
cheese = pd.DataFrame(
    {
        "first": ["John", "Mary"],
        "last": ["Doe", "Bo"],
        "height": [5.5, 6.0],
        "weight": [130, 150],
    }
)
cheese.melt(id_vars=["first", "last"], var_name="quantity")

dft = pd.DataFrame(
    {
        "A1970": ["a", "b", "c"],
        "A1980": ["d", "e", "f"],
        "B1970": [2.5, 1.2, 0.7],
        "B1980": [3.2, 1.3, 0.1],
        "id": [0, 1, 2],
    }
)
pd.wide_to_long(dft, ["A", "B"], i="id", j="year")

```

---

## `get_dummies()`, `from_dummies()` и `explode()`

* **`pd.get_dummies(data, prefix=..., prefix_sep='_', dummy_na=False, columns=..., drop_first=False, dtype=...)`:** кодирует категориальные/строковые/object столбцы (или указанные в `columns` столбцы любого типа) в индикаторные столбцы. `prefix` и `prefix_sep` задаются строкой, списком по числу столбцов или словарём `{столбец: префикс}`. `drop_first=True` удаляет первую категорию для снижения коллинеарности (столбцы с единственным уровнем при этом опускаются).
* **`pd.from_dummies(data, sep='_', default_category=None)`:** восстанавливает `Series` категорий из индикаторных столбцов; при кодировании `k - 1` столбцов `default_category` задаёт категорию по умолчанию.
* **`explode(column=..., ignore_index=False)`:** превращает каждый элемент спископодобного столбца (`Series.explode()` или `DataFrame.explode("col")`) в отдельную строку с дублированием метки индекса исходной строки. Пустые списки в `Series.explode()` заменяются на `NaN`, скаляры сохраняются.

```python
df_d = pd.DataFrame({"A": ["a", "b", "a"], "B": ["c", "c", "b"], "C": [1, 2, 3]})
pd.get_dummies(df_d, columns=["A"], prefix={"A": "grp"})

dummies_df = pd.DataFrame({"prefix_a": [0, 1, 0], "prefix_b": [1, 0, 1]})
pd.from_dummies(dummies_df, sep="_")

df_exp = pd.DataFrame([{"var1": "a,b,c", "var2": 1}, {"var1": "d,e,f", "var2": 2}])
df_exp.assign(var1=df_exp["var1"].str.split(",")).explode("var1")

```

---

## `crosstab()`, `cut()` и `factorize()`

* **`pd.crosstab(index, columns, values=None, rownames=None, colnames=None, aggfunc=None, margins=False, dropna=True, normalize=False)`:** строит таблицу сопряжённости (по умолчанию — таблицу частот). Поддерживает `Categorical` с `dropna=False` (включая пустые категории), агрегацию `values` через `aggfunc`, нормировку (`normalize=True`, `'index'`, `'columns'`) и итоги `margins=True`.
* **`pd.cut(x, bins, ...)`:** разбивает непрерывные значения на дискретные интервалы по числу равных интервалов (`bins=int`), списку границ (`bins=[...]`) или `IntervalIndex`.
* **`pd.factorize(values, ...)`:** кодирует одномерную последовательность в целочисленные метки (`labels`) и массив уникальных значений (`uniques`). Пропуски получают метку `-1`.

```python
ages = np.array([10, 15, 13, 12, 23, 25, 28, 59, 60])
pd.cut(ages, bins=[0, 18, 35, 70])

x = pd.Series(["A", "A", np.nan, "B", 3.14, np.inf], dtype=object)
labels, uniques = pd.factorize(x)
# labels -> array([ 0,  0, -1,  1,  2,  3])
# uniques -> Index(['A', 'B', 3.14, inf], dtype='object')

```
# `pandas.DataFrame.sample`  

Возвращает случайную выборку элементов (`Series` или `DataFrame`) вдоль указанной оси с поддержкой воспроизводимости через `random_state` и взвешенного отбора через `weights`.

```python
import pandas as pd

df = pd.DataFrame(
    {
        "num_legs": [2, 4, 8, 0],
        "num_wings": [2, 0, 0, 0],
        "num_specimen_seen": [10, 2, 1, 8],
    },
    index=["falcon", "dog", "spider", "fish"],
)

df["num_legs"].sample(n=3, random_state=1)
# fish      0
# spider    8
# falcon    2
# Name: num_legs, dtype: int64

```

---

## Параметры `DataFrame.sample`

* `n` (`int`, опционально) — число элементов вдоль оси для выборки. Несовместим с `frac`. По умолчанию равен `1`, если `frac=None`.
* `frac` (`float`, опционально) — доля элементов вдоль оси (`0.0`..`1.0` без возвращения; при значении больше 1 требуется `replace=True`). Несовместим с `n`.
* `replace` (`bool`, `False` по умолчанию) — разрешает повторный выбор тех же элементов (`True` — с возвращением, `False` — без возвращения).
* `weights` (`str` или `ndarray-like`, опционально) — веса вероятности отбора. При `None` вероятности равные. В `DataFrame` при `axis=0` принимает имя столбца; при передаче `Series` выравнивается по индексу (лишние метки индекса игнорируются, отсутствующие получают вес `0`). Веса автоматически нормализуются к сумме `1`; `NaN` в столбце весов приравниваются к `0`, бесконечные значения запрещены. При `replace=False` запрещается условие `(n * max(weights) / sum(weights)) > 1` во избежание смещения выборки.
* `random_state` (`int`, `array-like`, `BitGenerator`, `RandomState`, `Generator`, опционально) — seed или генератор случайных чисел для воспроизводимости.
* `axis` (`0` / `'index'`, `1` / `'columns'`, `None`, по умолчанию `None`) — ось выборки; при `None` используется ось по умолчанию для типа данных (для `Series` не используется).
* `ignore_index` (`bool`, `False` по умолчанию) — при `True` задаёт результирующему индексу метки `0, 1, ..., n - 1`.

---

## Примеры использования

```python
# Случайная выборка 50% строк с возвращением
df.sample(frac=0.5, replace=True, random_state=1)

# Увеличение выборки (frac > 1 требует replace=True)
df.sample(frac=2, replace=True, random_state=1)

# Взвешенная выборка по столбцу DataFrame
df.sample(n=2, weights="num_specimen_seen", random_state=1)
#         num_legs  num_wings  num_specimen_seen
# falcon         2          2                 10
# fish           0          0                  8

```


### 15.8. Опции pandas и генерация случайных чисел NumPy

# Настройки и опции (`pandas.options` и API конфигурации)  

`pandas` предоставляет API управления глобальными параметрами отображения, вычислений, ввода-вывода и поведения. Имена опций регистронезависимые и записаны через точку (например, `display.max_rows`).

```python
import pandas as pd

pd.options.display.max_rows = 999
pd.get_option("display.max_rows")
# 999

```

---

## Функции API и работа с регулярными выражениями

* **`pd.options.<раздел>.<параметр>`** — прямой доступ к опциям через атрибуты.
* **`pd.get_option(pat)` / `pd.set_option(pat, val)**` — получение и изменение значения опции.
* **`pd.reset_option(pat)`** — сброс одной или нескольких опций к значению по умолчанию.
* **`pd.describe_option(pat)`** — вывод описания опций, типов, значений по умолчанию и текущих значений (без аргументов выводит все доступные опции).
* **`pd.option_context(pat1, val1, pat2, val2, ...)`** — контекстный менеджер (`with`), временно меняющий опции только на время выполнения блока кода и возвращающий прежние значения после выхода.

**Сопоставление по шаблону (`re.search`):** функции API принимают шаблон регулярного выражения. Если шаблон совпадает ровно с одним ключом — операция выполняется, если ключей нет или их несколько — выбрасывается `OptionError`. В продакшене и библиотечном коде лучше указывать полное имя опции, чтобы код не сломался при добавлении новых опций с похожим именем.

```python
with pd.option_context("display.max_rows", 10, "display.precision", 2):
    # Внутри блока действуют временные настройки
    pass
# После выхода из блока настройки возвращаются к исходным

```

---

## Основные группы опций

| Раздел | Назначение | Ключевые опции |
| --- | --- | --- |
| `display.*` | Форматирование вывода `Series`/`DataFrame` в консоли и ноутбуках | `max_rows`, `min_rows`, `max_columns`, `max_colwidth`, `width`, `precision`, `chop_threshold`, `show_dimensions`, `large_repr`, `multi_sparse`, `expand_frame_repr`, `max_seq_items`, `max_categories`, `colheader_justify`, `date_dayfirst`, `date_yearfirst`, `encoding`, `memory_usage`, `max_info_rows`, `max_info_columns`, `max_dir_items`, `pprint_nest_depth`, `notebook_repr_html`, `html.border`, `html.table_schema`, `html.use_mathjax`, `unicode.east_asian_width`, `unicode.ambiguous_as_wide` |
| `compute.*` | Ускорение вычислений за счёт сторонних библиотек | `use_bottleneck`, `use_numba`, `use_numexpr` |
| `io.*` | Движки и поведение чтения/записи файлов | `parquet.engine`, `sql.engine`, `excel.xlsx.reader` / `writer`, `excel.xls.reader`, `excel.xlsm.reader` / `writer`, `excel.xlsb.reader`, `excel.ods.reader` / `writer`, `hdf.default_format`, `hdf.dropna_table` |
| `mode.*` | Режимы работы и ограничения выполнения | `max_threads`, `performance_warnings`, `string_storage`, `sim_interactive`; устаревшие/неактивные: `copy_on_write`, `chained_assignment` |
| `plotting.*` | Графический бэкенд и конвертеры дат/времени | `backend`, `matplotlib.register_converters` |
| `styler.*` | Рендеринг стилизованных таблиц (`DataFrame.style` — не влияет на обычный текстовый `repr`) | `format.decimal`, `format.precision`, `format.thousands`, `format.na_rep`, `format.formatter`, `format.escape`, `render.repr`, `render.max_rows`, `render.max_columns`, `render.max_elements`, `render.encoding`, `sparse.index`, `sparse.columns`, `html.mathjax`, `latex.environment`, `latex.hrules`, `latex.multicol_align`, `latex.multirow_align` |
| `future.*` | Флаги переходного поведения / совместимости версий | `infer_freq_returns_offset`, `distinguish_nan_and_na`, `python_scalars`; устаревшие: `infer_string`, `no_silent_downcasting` |

# Управление опциями, автозапуск и частые параметры отображения  

Дополнение к справочнику по опциям `pandas`: сброс по регулярному выражению, автозапуск в IPython, поведение параметров отображения и форматирование чисел/Unicode/Table Schema.

```python
import pandas as pd

# Сброс сразу всех опций, начинающихся на "display"
pd.reset_option("^display")

# Временное изменение настроек внутри контекста
with pd.option_context("display.max_rows", 10, "display.max_columns", 5):
    print(pd.get_option("display.max_rows"))

```

---

## Управление значениями и автозапуск в IPython

* `pd.reset_option(pat)` — сбрасывает опцию или группу опций по регулярному выражению (например, `pd.reset_option("^display")`).
* `pd.option_context(...)` — автоматически восстанавливает исходные значения после выхода из блока `with`.
* `mode.sim_interactive` — отладочный флаг имитации интерактивного режима.
* **Автозапуск в IPython:** разместите `.py` или `.ipy` скрипт в каталоге старта профиля (например, `$IPYTHONDIR/profile_default/startup`), чтобы импортировать `pandas` и задать нужные опции при запуске сессии.

```python
# Пример startup-скрипта для IPython
import pandas as pd

pd.set_option("display.max_rows", 999)
pd.set_option("display.precision", 5)

```

---

## Популярные опции отображения, чисел, Unicode и Table Schema

* **Строки и столбцы:** `display.max_rows` и `display.max_columns` задают порог усечения (заменяется на `...`). Когда строк больше `display.max_rows`, `display.min_rows` определяет число показываемых строк в усечённом выводе.
* **Перенос и режим усечения:** `display.expand_frame_repr` разрешает перенос широких таблиц на несколько строк/страниц; `display.large_repr` переключает вывод при превышении порогов между `'truncate'` (таблица с `...`) и `'info'` (сводка формата `df.info()`).
* **Ширина столбцов и лимиты `info()`:** `display.max_colwidth` обрезает длинные значения с `...` (с заданной длины или больше); `display.max_info_columns` и `display.max_info_rows` ограничивают вывод и подсчёт непустых значений в `df.info()` (переопределяется аргументом `show_counts=True` в `df.info()`).
* **Числа и заголовки:** `display.precision` задаёт число знаков после запятой для вывода (для округления самого `DataFrame` используется `.round()`); `display.chop_threshold` отображает числа с модулем меньше порога как `0` только при выводе, не меняя хранимые значения; `display.colheader_justify` задаёт выравнивание заголовков (`'right'` или `'left'`).
* **Unicode и `Table Schema`:** `display.unicode.east_asian_width=True` выравнивает символы восточноазиатской ширины и многие эмодзи (замедляет печать, включать только при необходимости); `display.unicode.ambiguous_as_wide=True` трактует символы «неоднозначной» ширины как двойные (работает только при включённом `display.unicode.east_asian_width`); `display.html.table_schema=True` включает публикацию `Table Schema` (сериализуется и публикуется только с учётом `display.max_rows`).

```python
import numpy as np

# Порог отображения малых чисел как 0 без изменения данных
s = pd.Series(np.linspace(-1.0, 1.0, 5))
with pd.option_context("display.chop_threshold", 0.5, "display.precision", 2):
    print(s)

```
# `numpy.random.seed`  

Переинициализирует глобальный экземпляр-одиночку `RandomState` в `numpy.random` заданным начальным значением (`seed`). Относится к устаревшему API (`legacy`) для совместимости со старым кодом.

```python
import numpy as np

# Устаревший способ через глобальный RandomState
np.random.seed(42)

# Рекомендуемый способ через изолированный Generator
rng = np.random.default_rng(42)

```

---

## Параметры и поведение

* `seed` (`None` по умолчанию) — начальное значение (seed) для переинициализации внутреннего генератора глобального `RandomState`.
* **Назначение:** обеспечивает воспроизводимость псевдослучайных последовательностей при вызове функций напрямую из `np.random` (например, `np.random.rand()`, `np.random.choice()`).

---

## Рекомендации по использованию

* **Предпочтительный подход:** вместо глобального состояния и `np.random.seed()` используйте отдельный объект `Generator`, созданный через `np.random.default_rng(seed)`. Это изолирует генератор от остального кода и модулей, которые также могут трогать `np.random`.
* **Когда оставлять `np.random.seed()`:** только при поддержке унаследованного кода, где уже используются функции уровня модуля `numpy.random.*` или глобальный `RandomState`.

# `numpy.random.randint`  

Возвращает случайные целые числа из дискретного равномерного распределения в полуоткрытом интервале от `low` (включительно) до `high` (исключительно). Если `high=None`, диапазон задаётся как от `0` (включительно) до `low` (исключительно). В новом коде рекомендуется использовать метод `.integers()` у экземпляра `Generator`.

```python
import numpy as np

# Устаревший вызов через legacy-API
np.random.randint(2, size=10)
# array([1, 0, 0, 0, 1, 1, 0, 0, 1, 0])

# Рекомендуемый аналог через Generator
rng = np.random.default_rng()
rng.integers(2, size=10)

```

---

## Параметры и особенности `dtype`

* `low` (`int` или массив целых чисел) — нижняя граница диапазона (включительно). При `high=None` выступает верхней границей (исключительно), а нижняя граница равна `0`.
* `high` (`int` или массив целых чисел, опционально) — верхняя граница диапазона (исключительно). При передаче массива должен содержать целочисленные значения; поддерживает broadcasting вместе с `low`.
* `size` (`int` или кортеж `int`, опционально) — форма выходного массива. При `None` возвращает одно число.
* `dtype` (`dtype`, опционально) — тип данных результата с родным порядком байт. По умолчанию соответствует C-типу `long` (32-битный на Windows и 32-битных платформах, 64-битный на 64-битных платформах — в отличие от стандартного `np.intp`, который с NumPy 2.0 является 64-битным на 64-битных платформах).

---

## Примеры: формы, границы и broadcasting

```python
# Двумерный массив 2x4 со значениями от 0 до 4 включительно
np.random.randint(5, size=(2, 4))

# Разные верхние границы для элементов массива
np.random.randint(1, [3, 5, 10])

# Разные нижние границы для элементов массива
np.random.randint([1, 5, 7], 10)

# Broadcasting границ в массив 2x4 с типом uint8
np.random.randint([1, 3, 5, 7], [[10], [20]], dtype=np.uint8)
# array([[ 8,  6,  9,  7],
#        [ 1, 16,  9, 12]], dtype=uint8)

```
# `numpy.random.default_rng` и класс `Generator`  

`Generator` — современный генератор псевдослучайных чисел в NumPy, заменяющий устаревший `RandomState`. Он разделяет управление состоянием и генерацию битов (`BitGenerator`, по умолчанию `PCG64`) и преобразование битов в числа нужного распределения. Рекомендуемый конструктор — `np.random.default_rng(seed=None)`.

```python
import numpy as np

rng = np.random.default_rng(seed=42)
# Generator(PCG64)

rng.random((2, 2))
rng.integers(low=0, high=10, size=3)

```

---

## Конструирование, сидирование и гарантии совместимости

* **`np.random.default_rng(seed=None)`:** создаёт `Generator` с `PCG64`. При `seed=None` берёт свежую энтропию из ОС; целые числа или последовательности целых передаются в `SeedSequence`; можно также передать готовый `SeedSequence`, `BitGenerator`, `Generator` (возвращается без изменений) или `RandomState` (приводится к `Generator`). Не хранит глобальный экземпляр.
* **`Generator(bit_generator)`:** принимает экземпляр `BitGenerator` (например, `PCG64()` или `MT19937()`). Большинство методов поддерживают `size` (`None` — скаляр, `int` — 1D-массив, `tuple` — массив заданной формы).
* **Состояние и параллелизм:** свойство `rng.bit_generator` возвращает базовый `BitGenerator`, а `rng.spawn(n_children)` создаёт `n_children` независимых дочерних генераторов.
* **Отсутствие гарантий обратной совместимости потока:** при улучшении алгоритмов битовый поток и сгенерированные последовательности могут меняться между версиями NumPy.

---

## Базовые методы и перестановки (`shuffle`, `permutation`, `permuted`)

* **Базовая генерация:** `integers(low, high=None, size=None, dtype=int, endpoint=False)` (при `endpoint=True` верхняя граница включается), `random(size=None, dtype=np.float64, out=None)` (в `[0.0, 1.0)`), `choice(a, size=None, replace=True, p=None, axis=0, shuffle=True)`, `bytes(length)`.

| Метод | Копия или на месте (`in-place`) | Поведение по `axis` |
| --- | --- | --- |
| `shuffle(x, axis=0)` | На месте (`in-place`), работает и с не-NumPy последовательностями (например, списками) | Как 1D вдоль `axis` (переставляет строки при `axis=0`, столбцы целиком при `axis=1`) |
| `permutation(x, axis=0)` | Возвращает копию (или переставляет диапазон `0..x-1` при `int x`) | Как 1D вдоль `axis` (переставляет строки или столбцы целиком) |
| `permuted(x, axis=None, out=None)` | Копия по умолчанию; на месте при `out=x` (возвращает `out`) | Независимо по каждому срезу вдоль `axis` (аналогично `np.sort`) |

```python
rng = np.random.default_rng(0)
x = np.arange(15).reshape(3, 5)

# Перестановка столбцов целиком (копия)
rng.permutation(x, axis=1)

# Независимое перемешивание элементов внутри каждой строки на месте
y = rng.permuted(x, axis=1, out=x)
assert y is x

# Перемещение списка на месте
items = ["A", "B", "C", "D"]
rng.shuffle(items)

```

---

## Распределения вероятностей в `Generator`

`Generator` предоставляет широкий набор методов для выборок из распределений:

* **Непрерывные и базовые:** `beta`, `chisquare`, `exponential`, `f`, `gamma`, `gumbel`, `laplace`, `logistic`, `lognormal`, `normal`, `pareto`, `power`, `rayleigh`, `standard_cauchy`, `standard_exponential`, `standard_gamma`, `standard_normal`, `standard_t`, `triangular`, `uniform`, `vonmises`, `wald`, `weibull`.
* **Дискретные и многомерные:** `binomial`, `dirichlet`, `geometric`, `hypergeometric`, `logseries`, `multinomial`, `multivariate_hypergeometric`, `multivariate_normal`, `negative_binomial`, `noncentral_chisquare`, `noncentral_f`, `poisson`, `zipf`.


### 15.9. Итерация, индексы, выборка, память, типы и категории

# `pandas.DataFrame.iterrows`  

Генерирует пары `(index, Series)` для строк `DataFrame`: индекс строки (метка или кортеж для `MultiIndex`) и данные строки в виде `Series` с индексом из столбцов таблицы. Из-за приведения типов внутри строки `dtypes` могут не сохраняться между строками; для скорости и сохранения типов предпочтительнее `itertuples()`.

```python
import pandas as pd

df = pd.DataFrame([[1, 1.5]], columns=["int", "float"])

for idx, row in df.iterrows():
    print(idx, row["int"], row["float"])

row_sample = next(df.iterrows())[1]
row_sample.dtype
# dtype('float64')
df["int"].dtype
# dtype('int64')

```

---

## Возвращаемые значения и важные ограничения

* **Формат итерации:** каждая итерация возвращает кортеж `(index, data)`, где `index` — метка строки (или кортеж меток при `MultiIndex`), а `data` — `Series` со столбцами `DataFrame` в качестве индекса.
* **Потеря исходных `dtype`:** поскольку `Series` является одномерным объектом с единым `dtype`, значения разных столбцов одной строки приводятся к общему типу (например, `int` и `float` станут `float64`), поэтому `dtype` может меняться от строки к строке.
* **Запрет изменения при обходе:** не изменяйте `DataFrame` или объект `row` во время итерации по `iterrows()`. В зависимости от типов данных возвращается копия, а не представление (`view`), поэтому запись в `row` может не отразиться на исходной таблице или вести себя непредсказуемо.

---

## Связанные методы обхода `DataFrame`

* **`DataFrame.itertuples()`:** возвращает именованные кортежи (`namedtuple`) значений строк — обычно работает быстрее `iterrows()` и лучше сохраняет типы данных полей.
* **`DataFrame.items()`:** итерирует по парам `(column_name, Series)` вдоль столбцов (сохраняя `dtype` каждого столбца).

# `pandas.DataFrame.set_index`  

Устанавливает индекс строк `DataFrame` на основе существующих столбцов или массивов подходящей длины (заменяя текущий индекс или дополняя его). По умолчанию возвращает новый `DataFrame`.

```python
import pandas as pd

df = pd.DataFrame(
    {
        "month": [1, 4, 7, 10],
        "year": [2012, 2014, 2013, 2014],
        "sale": [55, 40, 84, 31],
    }
)

# Один столбец в качестве индекса
df.set_index("month")

# Составной MultiIndex из нескольких столбцов
df.set_index(["year", "month"])

```

---

## Параметры и поведение

* `keys` (метка, массив или список меток/массивов) — имя столбца, массив той же длины (`Series`, `Index`, `np.ndarray`, `Iterator`) или их комбинация в списке для построения `Index` либо `MultiIndex`.
* `drop` (`bool`, по умолчанию `True`) — удаляет столбцы, использованные для индекса, из таблицы; при `False` оставляет их в столбцах.
* `append` (`bool`, по умолчанию `False`) — при `True` добавляет новые уровни к текущему индексу; при `False` заменяет текущий индекс.
* `inplace` (`bool`, по умолчанию `False`) — изменяет объект на месте (`True`) или возвращает новый (`False`). Устарел с версии `3.1.0` и будет удалён в `pandas 4.0` (согласно PDEP-8).
* `verify_integrity` (`bool`, по умолчанию `False`) — проверяет новый индекс на дубликаты. Устарел с версии `3.0.0` и будет удалён в будущей версии; вместо него проверяйте `result.index.is_unique` напрямую.
* **Частота (`freq`) временных индексов:** столбцы и `Series` не хранят `freq`, поэтому при создании `DatetimeIndex` или `TimedeltaIndex` из столбца `freq` будет `None` (при необходимости задайте `.index.freq` вручную). Если передать готовый индекс в `keys`, его `freq` сохраняется.

---

## Примеры: массивы, `Series` и `append`

```python
s = pd.Series([1, 2, 3, 4])

# MultiIndex из Index и столбца
df.set_index([pd.Index([1, 2, 3, 4]), "year"])

# MultiIndex из двух Series
df.set_index([s, s**2])

# Добавление уровня к существующему индексу
df.set_index("month").set_index("year", append=True)
#              sale
# month  year
# 1      2012    55
# 4      2014    40
# 7      2013    84
# 10     2014    31

```

---

## Связанные методы

* **`DataFrame.reset_index()`** — обратная операция: переносит уровни индекса в столбцы и возвращает стандартный числовой индекс.
* **`DataFrame.reindex()` / `DataFrame.reindex_like()**` — выравнивает или расширяет объект под заданный индекс/оси.

# Индексация и выборка данных (`[]`, `.loc`, `.iloc`, `.select()`, доступ по атрибуту)  

В `pandas` выборка и присваивание срезов выполняются через оператор `[]`, доступ по атрибуту (`.col`), метод `DataFrame.select()` и явные аксессоры по осям **`.loc`** (по меткам и булевым маскам) и **`.iloc`** (по целым позициям и булевым маскам). В продакшен-коде предпочтительны оптимизированные аксессоры `.loc` и `.iloc`.

```python
import numpy as np
import pandas as pd

dates = pd.date_range("2000-01-01", periods=8)
df = pd.DataFrame(
    np.arange(32, dtype=float).reshape(8, 4),
    index=dates,
    columns=["A", "B", "C", "D"],
)

df.loc[dates[0] : dates[2], ["A", "C"]]
df.iloc[0:3, [0, 2]]

```

---

## Аксессоры `.loc` и `.iloc`

* **`.loc` (метки и булевы массивы):** поднимает `KeyError`, если запрошенные метки отсутствуют. Поддерживает одиночную метку (например, `5` или `'a'` — трактуется как метка индекса, а не позиция), список/массив меток, срез меток `'a':'f'` (оба конца включены, если присутствуют в индексе), булев массив (`NA` трактуются как `False`), вызываемый объект (`callable(obj)`) и кортеж индексов осей `(row_idx, col_idx)`.
* **`.iloc` (позиции `0..n-1` и булевы массивы):** поднимает `IndexError` при выходе за границы, кроме срезов (по правилам Python/NumPy). Поддерживает целое число, список/массив целых, срез целых `1:7`, булев массив (`NA` трактуются как `False`), `callable(obj)` и кортеж позиций `(row_pos, col_pos)`.
* **Вызываемые объекты (`callable`):** передаются в `.loc`, `.iloc` и `[]` как функция от вызывающего `Series`/`DataFrame`. Распаковка кортежа ключей на оси выполняется до вызова `callable`, поэтому вернуть кортеж `(row_indexer, col_indexer)` из одного `callable` для одновременной индексации двух осей нельзя.
* **Пропущенные оси:** не указанные оси считаются равными `:` (например, `df.loc['a']` эквивалентно `df.loc['a', :]`).

---

## Базовая индексация через `[]` и размерность результата

* **Скалярная метка** у `Series` (`s[label]`) возвращает скаляр; **имя столбца** у `DataFrame` (`df[colname]`) возвращает `Series`.
* **Список меток** у `DataFrame` (`df[[colname]]` или `df[list_of_colnames]`) возвращает `DataFrame` с нужным порядком столбцов (при отсутствии столбца возникает ошибка).
* **Поведение в `.loc`:** список меток сохраняет ось (даже из одного элемента, например `df.loc[:, ["A"]]` возвращает `DataFrame`), а скалярная метка уменьшает размерность при уникальных метках оси (при дубликатах на оси `.loc[:, "A"]` вернёт `DataFrame`).
* **Срезы через `[]`:** в `Series` работают как в `ndarray` (`s[:5]`, `s[::2]`, `s[::-1]`; при вещественном индексе срез работает по позиции); в `DataFrame` срез `df[:3]` или `df[::-1]` выбирает строки.

```python
s = pd.Series(np.arange(5), index=list("abcde"))
s.loc[["a", "c", "e"]]
# a    0
# c    2
# e    4
# dtype: int64

df_rc = pd.DataFrame(np.arange(25).reshape(5, 5), index=list("abcde"), columns=list("abcde"))
df_rc.loc[["a", "c", "e"], ["b", "d"]]

```

---

## Выравнивание при присваивании, `DataFrame.select()` и доступ по атрибуту

* **Выравнивание осей при записи:** при присваивании через `.loc` выполняется выравнивание по осям до записи — поэтому `df.loc[:, ["B", "A"]] = df[["A", "B"]]` не меняет столбцы местами. Для перестановки значений столбцов через `.loc` передают сырой массив `.to_numpy()`, а через `.iloc` выравнивание осей не выполняется (`df.iloc[:, [1, 0]] = df[["A", "B"]]` изменяет данные). Присваивание словаря строке поддерживается, например `df.iloc[1] = {"A": 9.0, "B": 99.0}`.
* **`DataFrame.select()`:** метод для цепочек операций — выбирает столбцы по аргументам или списку, а также поддерживает вычисляемые столбцы через выражения `pd.col(...)` или `callable` (позиционные сохраняют исходное имя, именованные задают новое имя, последующие могут ссылаться на уже вычисленные в том же вызове, включая перезапись одноимённых столбцов с возможностью дублирования имён столбцов).
* **Доступ по атрибуту (`.attr`):** позволяет читать или изменять существующий элемент `Series` или существующий столбец `DataFrame`, если имя — корректный идентификатор Python и не конфликтует с методами или служебными именами (`index`, `major_axis`, `minor_axis`, `items`). Создание нового столбца через `df.new_col = ...` создаёт атрибут и вызывает `UserWarning` — для новых столбцов используйте `df["new_col"] = ...`.

```python
df.select("A", pd.col("B") * 2, C=pd.col("A") + pd.col("B"), D=pd.col("C") > 0)

# Обмен значений столбцов через .loc с .to_numpy()
df_swap = df[["A", "B"]].copy()
df_swap.loc[:, ["B", "A"]] = df_swap[["A", "B"]].to_numpy()

```
# Выборка по меткам (`.loc`), по позиции (`.iloc`), через `callable` и `reindex`  

Аксессор `.loc` работает строго по меткам индекса и булевым маскам (включая оба конца среза при наличии меток в индексе), `.iloc` — по 0-базированным целым позициям (с полуоткрытыми срезами в стиле Python/NumPy), а `callable` позволяет подставлять динамические индексы в цепочках операций.

```python
import numpy as np
import pandas as pd

dfl = pd.DataFrame(
    np.arange(20, dtype=float).reshape(5, 4),
    columns=list("ABCD"),
    index=pd.date_range("2013-01-01", periods=5),
)

# Строковое представление дат приводится к границе DatetimeIndex
dfl.loc["2013-01-02" : "2013-01-04", ["A", "C"]]

```

---

## Выборка по меткам (`.loc`) и срезы

* **Строгая совместимость типов:** срезы с несовместимыми/неконвертируемыми типами (например, `dfl.loc[2:3]` при `DatetimeIndex`) вызывают `TypeError`, а отсутствующие метки при прямом обращении — `KeyError`. Строковые даты в срезах `DatetimeIndex` конвертируются в границы индекса.
* **Включённые границы:** в `.loc[start:stop]` включаются и `start`, и `stop`, если они присутствуют в индексе.
* **Сортировка и дубликаты при срезах:** если границы отсутствуют в индексе, срез работает только для отсортированного индекса (выбирая элементы в диапазоне ранга между границами); на несортированном индексе при отсутствии хотя бы одной границы или при дубликатах на границах среза возникает ошибка.
* **Шаг в срезе `.loc[start:stop:step]`:** `start` и `stop` задают границы по меткам (включительно), а `step` шагает по позициям внутри этого диапазона.
* **Булевы маски:** значения `<Expansion term="pd.NA">Отсутствующее значение в типе данных `boolean`в`pandas`.</Expansion>` в булевом индексе трактуются как `False`.

```python
s_step = pd.Series(range(10), index=list("abcdefghij"))
# Старт с 'b' (поз. 1), стоп на 'i' (поз. 8), шаг 2 по позициям -> 'b', 'd', 'f', 'h'
s_step.loc["b":"i":2]

```

---

## Выборка по позиции (`.iloc`), `callable` и комбинирование

* **Границы и выход за пределы:** `.iloc` использует 0-базированную индексацию и полуоткрытые срезы `[start, stop)`. Срезы за пределами оси допустимы и могут вернуть пустой объект/ось, тогда как одиночный индекс или список с индексом вне диапазона вызывают `IndexError`.
* **Вызываемые объекты (`callable`):** функция от одного аргумента (вызываемого `Series` или `DataFrame`), возвращающая допустимый индексатор. Удобна для цепочек методов без промежуточных переменных; распаковка кортежа `(rows, cols)` происходит до вызова `callable`, поэтому вернуть кортеж из одного `callable` для двух осей нельзя.
* **Сочетание позиций и меток:** используйте `.index[[...]]` / `.columns.get_loc(...)` / `.columns.get_indexer([...])` для перевода позиций в метки или меток в позиции.

```python
df1 = pd.DataFrame(
    np.arange(24, dtype=float).reshape(6, 4),
    index=list("abcdef"),
    columns=list("ABCD"),
)

# Цепочка с callable и перевод позиций/меток
df1.loc[lambda d: d["A"] > 5, lambda d: ["A", "C"]]
df1.loc[df1.index[[0, 2]], "A"]
df1.iloc[[0, 2], df1.columns.get_indexer(["A", "B"])]

```

---

## Выборка с отсутствующими ключами через `.reindex()`

* **`.reindex(labels)`:** идиоматичный способ запросить набор меток, включая отсутствующие (для них подставляется `NaN`, что может изменить `dtype` результата на вещественный).
* **Только существующие ключи с сохранением `dtype`:** `s.loc[s.index.intersection(labels)]`.
* **Ограничение при дубликатах:** вызов `.reindex()` на оси с дублирующимися метками (включая результат `s.loc[s.index.intersection(labels)].reindex(labels)`, если в нём есть дубликаты) вызывает `ValueError`.

```python
s_re = pd.Series([1, 2, 3], index=[0, 1, 2])
s_re.reindex([1, 2, 3])
# 1    2.0
# 2    3.0
# 3    NaN
# dtype: float64

s_re.loc[s_re.index.intersection([1, 2, 3])]
# 1    2
# 2    3
# dtype: int64

```

# Выборка случайных элементов, расширение осей, быстрый скалярный доступ, фильтрация, `isin`, `where`/`mask` и `query()`  

Блок охватывает методы случайной выборки (`.sample()`), добавление новых ключей при присваивании, быстрый скалярный доступ (`.at`/`.iat`), булеву фильтрацию (`[]`, `.filter()`, `.isin()`), условную замену/маскирование (`.where()`, `.mask()`, `np.where()`, `np.select()`) и строковые выражения в `DataFrame.query()`.

```python
import numpy as np
import pandas as pd

s = pd.Series(np.arange(6))
s.sample(n=3, random_state=42)

```

---

## Случайная выборка (`.sample()`) и расширение при присваивании

* **`.sample(n=None, frac=None, replace=False, weights=None, random_state=None, axis=None, ignore_index=False)`:** по умолчанию возвращает 1 строку; поддерживает выборку по столбцам (`axis=1`), с возвращением (`replace=True`) и взвешенный отбор (`weights` — список, массив, `Series` с выравниванием по индексу или имя столбца при `axis=0`). `NaN` в весах приравниваются к `0`, `inf` запрещены, веса нормализуются к сумме `1`.
* **Расширение при присваивании (enlargement):** присваивание по несуществующему ключу через `.loc` (или `[]` для `Series`) добавляет новую строку или столбец, заполняя пропуски для несовпавших позиций значением `NaN`.

```python
df_w = pd.DataFrame({"col1": [9, 8, 7, 6], "weight_column": [0.5, 0.4, 0.1, 0]})
df_w.sample(n=2, weights="weight_column", random_state=1)

df_enlarge = pd.DataFrame({"A": [0, 2, 4], "B": [1, 3, 5]})
df_enlarge.loc[:, "C"] = df_enlarge["A"]
df_enlarge.loc[3] = 5

```

---

## Быстрый скалярный доступ (`.at` / `.iat`) и булева фильтрация

* **`.at[row_label, col_label]` и `.iat[row_pos, col_pos]`:** быстрый доступ и запись одного скалярного элемента по меткам или позициям (аналогично `.loc` и `.iloc` для скаляров). Расширение объекта через `.at` по отсутствующему ключу устарело — для новых ключей используйте `.loc`.
* **Булевы маски и скобки:** используйте побитовые операторы `|` (или), `&` (и), `~` (не) и обязательно берите сравнения в скобки: `(df["A"] > 2) & (df["B"] < 3)`. В `.iloc` передаётся булев массив/`ndarray` (например, `s.values`), тогда как булева `Series` в `.iloc` вызывает `ValueError`.
* **`DataFrame.filter()` / `Series.filter()`:** поддерживает булеву маску, `callable` или выражение `pd.col(...)` через параметр `cond` (позиционно или по имени), фильтрацию столбцов при `axis=1` и обработку пропусков маски через `na` (`False` по умолчанию, `True` или `"raise"`).

```python
df_bool = pd.DataFrame({"A": [1, 2, 3], "B": [4, 5, 6]}, index=list("abc"))
mask_s = df_bool["A"] > 2

df_bool.loc[mask_s, "B"]
df_bool.iloc[mask_s.values, 1]
df_bool.filter(pd.col("A") > 1)

```

---

## Проверка вхождения (`.isin()`), `.where()`, `.mask()` и `.query()`

* **`.isin(values)`:** для `Series` и `Index` возвращает булеву маску вхождения в `values`; у `MultiIndex` поддерживает параметр `level`. Для `DataFrame` принимает последовательность (маска той же формы) или словарь `{столбец: список_значений}`; комбинируется с `.any()` / `.all(axis=1)`.
* **`.where(cond, other=nan, ...)` и `.mask(cond, other=nan, ...)`:** сохраняют исходную форму объекта. `.where()` оставляет значения там, где `cond` истинно, а в остальных местах подставляет `other` (по умолчанию `NaN`; поддерживает выравнивание по `axis` и `level` и `callable` для `cond` и `other`). `.mask()` действует противоположно: маскирует значения там, где `cond` истинно. Альтернативы для условного формирования столбцов — `np.where()` и `np.select()`.
* **`DataFrame.query(expr)`:** фильтрует строки по строковому выражению. Если имя столбца совпадает с именем индекса, приоритет у столбца; обратиться к индексу можно через `index` (или `ilevel_0` при наличии столбца `index`).

```python
df_q = pd.DataFrame({"a": [1, 2, 3, 4], "b": [2, 3, 4, 5], "c": [3, 4, 5, 6]})
df_q.query("(a < b) & (b < c)")

df_q.where(df_q > 2, other=0)
df_q.mask(df_q <= 2, other=-1)

```

# Синтаксис `query()` для `MultiIndex`, операторы и производительность, дубликаты и `.get()`  

Метод `DataFrame.query()` поддерживает обращение к уровням `MultiIndex`, логические слова (`and`, `or`, `not`), цепочки сравнений и `in` / `not in` (аналог `.isin()`). Для поиска и удаления дубликатов используются `duplicated()` и `drop_duplicates()`, а для безопасного чтения по ключу с запасным значением — `.get()`.

```python
import numpy as np
import pandas as pd

idx = pd.MultiIndex.from_arrays(
    [["red", "green", "red"], ["ham", "eggs", "ham"]],
    names=["color", "food"],
)
df_mi = pd.DataFrame(np.arange(6, dtype=float).reshape(3, 2), index=idx, columns=["x", "y"])

# Обращение к именованному уровню индекса как к столбцу
df_mi.query('color == "red"')

# Обращение к безымянному уровню по соглашению ilevel_<N>
df_mi.index.names = [None, None]
df_mi.query('ilevel_0 == "red"')

```

---

## `MultiIndex` в `query()`, синтаксис и производительность

* **Уровни `MultiIndex`:** именованные уровни доступны по имени напрямую (`color == "red"`), а безымянные — через `ilevel_0`, `ilevel_1` и так далее.
* **Единый запрос для нескольких таблиц:** удобно применять одну строку выражения через `map(lambda frame: frame.query(expr), frames)` к набору `DataFrame` с общими именами столбцов или уровней индекса.
* **Синтаксис и операторы:** поддерживаются цепочки сравнений (`0.0 <= a <= c <= 0.5`), слова `and`, `or`, `not` наряду с `&`, `|`, `~`, а также `in` / `not in` и `==` / `!=` со списком значений (`c == [1, 2]`, `a in b`). Сами операции `in` / `not in` выполняются в Python, тогда как совместимые подвыражения (например, `b + c + d` в `a in b + c + d`) вычисляются через `numexpr`.
* **Производительность:** ускорение за счёт движка `numexpr` в `DataFrame.query()` заметно на крупных таблицах — ориентировочно от 100 000 строк и более.

```python
df_q = pd.DataFrame(
    {
        "a": list("aabbcc"),
        "b": list("aaabbb"),
        "c": [1, 2, 1, 2, 3, 1],
        "d": [3, 0, 6, 2, 7, 8],
        "flag": [True, False, True, False, True, False],
    }
)

df_q.query("a in b and c < d and not flag")
df_q.query("c == [1, 2]")

```

---

## Дубликаты (`duplicated`, `drop_duplicates`) и метод `.get()`

* **`duplicated(subset=None, keep='first')` и `drop_duplicates(subset=None, keep='first', ...)`:** определяют или удаляют повторяющиеся строки по всем столбцам или по указанному списку `subset`. Параметр `keep` задаёт целевые строки: `'first'` (по умолчанию — оставляет первое вхождение), `'last'` (оставляет последнее) или `False` (отмечает/удаляет все дубликаты).
* **Дубликаты в индексе:** используйте `df.index.duplicated(keep=...)` и булеву индексацию `df[~df.index.duplicated()]`.
* **Метод `.get(key, default=None)`:** работает на `Series` и `DataFrame` подобно `dict.get()` — возвращает значение по ключу `key` или `default`, если ключ отсутствует (без `KeyError`).

```python
df_dup = pd.DataFrame(
    {
        "a": ["one", "one", "two", "two", "three"],
        "b": ["x", "y", "x", "y", "x"],
        "c": [1, 2, 3, 4, 5],
    }
)

df_dup.duplicated(["a", "b"])
df_dup.drop_duplicates("a", keep="last")

df_idx_dup = pd.DataFrame({"val": [10, 20, 30]}, index=["k1", "k1", "k2"])
df_idx_dup[~df_idx_dup.index.duplicated()]

s_get = pd.Series([1, 2, 3], index=["a", "b", "c"])
s_get.get("x", default=-1)
# -1

```
# Поиск по парам меток, объекты `Index`, управление индексом и присваивание  

Блок охватывает выборку значений по парам `(row_label, col_label)` вместо удалённого `DataFrame.lookup()`, работу с `Index` и `MultiIndex`, установку/сброс индекса, правило Copy-on-Write в `pandas 3.0` и различия между заменой столбца и записью на месте.

```python
import numpy as np
import pandas as pd

# Поиск по парам меток для однородных столбцов через NumPy
def pd_lookup_hom(df, row_labels, col_labels):
    rows = df.index.get_indexer(row_labels)
    df = df.loc[:, sorted(set(col_labels))]
    cols = df.columns.get_indexer(col_labels)
    return df.to_numpy()[rows, cols]

```

---

## Поиск значений по парам меток строк и столбцов

* **`DataFrame.lookup()` удалён:** метод устарел в `1.2.0` и удалён в `2.0.0`.
* **Однородные столбцы (`pd_lookup_hom`):** быстрее всего получить позиции через `.get_indexer(...)`, взять подмножество столбцов и проиндексировать `df.to_numpy()[rows, cols]`.
* **Разнородные столбцы (`pd_lookup_het`):** сначала сужают строки и столбцы через `.take(np.unique(...))` без лишних преобразований в NumPy, затем вычисляют линейный индекс `flat_index = rows + cols * len(sub)` по `sub.melt()["value"]`.

---

## Объекты `Index`, `MultiIndex` и операции `set_index` / `reset_index`

* **`pd.Index` и метаданные:** ведёт себя как упорядоченное мультимножество (допускает дубликаты); поддерживает явный `dtype` (`"string"`, `"int8"`, `"float32"` и др.) и `name`. Методы `.rename(...)`, `.set_names(...)`, `.set_levels(...)`, `.set_codes(...)` по умолчанию возвращают копию (поддерживают аргумент `level` для `MultiIndex`).
* **Теоретико-множественные операции:** `.union()`, `.intersection()`, `.difference()`, `.symmetric_difference()` возвращают отсортированный по возрастанию `Index`; при объединении `int` и `float` целые приводятся к `float64`.
* **Пропуски в `Index`:** допустимы (`NaN`, `NaT`), но нежелательны из-за неявного исключения в ряде операций; заполняются через `.fillna(value)`.
* **`set_index()` и `reset_index()`:** `set_index(keys, drop=True, append=False)` задаёт новый `Index` или `MultiIndex` (или добавляет уровни при `append=True`). `reset_index(level=..., drop=False)` переносит уровни индекса в столбцы или отбрасывает их при `drop=True`. Произвольный индекс можно назначить напрямую через `df.index = ...`.

```python
idx1 = pd.Index([0, 1, 2])
idx2 = pd.Index([0.5, 1.5])
idx1.union(idx2)
# Index([0.0, 0.5, 1.0, 1.5, 2.0], dtype='float64')

data = pd.DataFrame({"a": ["bar", "foo"], "b": ["one", "two"], "val": [1, 2]})
frame = data.set_index(["a", "b"])
frame.reset_index(level="b")

```

---

## Copy-on-Write (`pandas 3.0`), выравнивание `Series` и сохранение `dtype`

* **Цепочечная индексация при записи:** в `pandas 3.0` по умолчанию включён Copy-on-Write, поэтому присваивание через цепочечную индексацию не работает.
* **Выравнивание `Series` по индексу:** при присваивании `Series` (`df[col] = s` или `df.loc[:, col] = s`) значения сопоставляются по меткам индекса `DataFrame`, а не по позиции; отсутствующие метки получают `NaN`. Для позиционного переноса значений без выравнивания используйте `.to_numpy()` или `.reindex(df.index)`.
* **Замена столбца vs запись на месте:** `df[col] = value` заменяет столбец и выводит новый `dtype` из `value`, из-за чего у `ExtensionDtype` (`category`, `Int64`, `boolean`, `string`) исходный тип может измениться. `df.loc[:, col] = value` (и `df.iloc[:, i] = value`) обновляет значения на месте, сохраняя существующий `dtype` столбца и поднимая `TypeError` при несовместимом значении.

```python
df_ext = pd.DataFrame({"a": pd.array([1, 2], dtype="Int64")})

# Запись на месте сохраняет nullable dtype Int64
df_ext.loc[:, "a"] = 5
df_ext.dtypes["a"]
# Int64Dtype()

```
# `pandas.DataFrame.info`  

Выводит в консоль (или в переданный буфер) краткую сводку по `DataFrame`: тип и размер индекса, список столбцов, число непустых (`non-NA`) значений, типы `dtype`, сводку по типам и оценку объёма памяти. Возвращает `None`.

```python
import pandas as pd

df = pd.DataFrame(
    {
        "int_col": [1, 2, 3, 4, 5],
        "text_col": ["alpha", "beta", "gamma", "delta", "epsilon"],
        "float_col": [0.0, 0.25, 0.5, 0.75, 1.0],
    }
)

df.info()

```

---

## Параметры и поведение `DataFrame.info`

* `verbose` (`bool`, опционально) — выводить ли подробный список столбцов (`True`) или только краткую сводку по количеству столбцов и типам (`False`). По умолчанию опирается на `pd.options.display.max_info_columns`.
* `buf` (записываемый буфер, по умолчанию `sys.stdout`) — куда направлять вывод (например, `io.StringIO()` для захвата строки и записи в файл).
* `max_cols` (`int`, опционально) — порог числа столбцов, после которого подробный вывод переключается на сокращённый. По умолчанию берётся из `pd.options.display.max_info_columns`.
* `memory_usage` (`bool` или `'deep'`, опционально) — показывать ли оценку памяти элементов таблицы вместе с индексом (по умолчанию `pd.options.display.memory_usage`). Значение `True` выводит оценку в двоичных единицах по `dtype` и числу строк; `False` скрывает блок памяти; `'deep'` выполняет глубокую интроспекцию реального потребления памяти (дороже по вычислениям).
* `show_counts` (`bool`, опционально) — показывать ли число непустых значений (`Non-Null Count`). По умолчанию показывается только если размер таблицы меньше порогов `pd.options.display.max_info_rows` и `pd.options.display.max_info_columns`; `True` включает всегда, `False` отключает всегда.

---

## Примеры: буфер вывода и глубокая оценка памяти

```python
import io
import numpy as np

# Запись вывода df.info() в строку и файл
buffer = io.StringIO()
df.info(buf=buffer)
info_text = buffer.getvalue()

# Глубокая оценка памяти на большом DataFrame
big_df = pd.DataFrame(
    {
        "c1": np.random.choice(["a", "b", "c"], size=100_000),
        "c2": np.random.choice(["x", "y", "z"], size=100_000),
    }
)
big_df.info(memory_usage="deep")

```

---

## Связанные методы

* **`DataFrame.describe()`** — вычисляет описательные статистики (среднее, квантили, счётчики и др.) по столбцам.
* **`DataFrame.memory_usage()`** — возвращает объём памяти по каждому столбцу (и индексу) в виде `Series` вместо текстового отчёта.

# `pandas.DataFrame.memory_usage`  

Возвращает `Series` с потреблением памяти в байтах по каждому столбцу (и опционально по индексу). Используется в `DataFrame.info()` по умолчанию; скрыть блок памяти в `info()` можно через `pd.options.display.memory_usage = False`.

```python
import numpy as np
import pandas as pd

dtypes = ["int64", "float64", "complex128", "object", "bool"]
data = {t: np.ones(shape=5000, dtype=int).astype(t) for t in dtypes}
df = pd.DataFrame(data)

df.memory_usage()
# Index           132
# int64         40000
# float64       40000
# complex128    80000
# object        40000
# bool           5000
# dtype: int64

```

---

## Параметры и поведение `DataFrame.memory_usage`

* `index` (`bool`, по умолчанию `True`) — при `True` добавляет потребление памяти индекса первым элементом (`Index`) возвращаемой `Series`; при `False` возвращает только столбцы.
* `deep` (`bool`, по умолчанию `False`) — при `False` для столбцов типа `object` учитывается только размер указателей/буфера без глубокой оценки объектов Python. При `True` выполняется глубокая интроспекция элементов `object` для оценки реального потребления памяти на уровне системы/интерпретатора.

---

## Примеры: `index=False`, `deep=True` и `Categorical`

```python
# Без учёта индекса
df.memory_usage(index=False)

# Глубокая оценка памяти для object-столбцов
df.memory_usage(deep=True)
# Index            132
# int64          40000
# float64        40000
# complex128     80000
# object        180000
# bool            5000
# dtype: int64

# Экономия памяти для столбца с повторяющимися значениями через category
df["object"].astype("category").memory_usage(deep=True)
# 5140

```

---

## Связанные методы и объекты

* **`ndarray.nbytes`** — объём памяти в байтах, занимаемый элементами массива NumPy.
* **`Series.memory_usage()`** — объём памяти отдельного `Series`.
* **`Categorical`** — компактное представление для столбцов с большим числом повторяющихся значений.
* **`DataFrame.info()`** — текстовая сводка по таблице, включающая оценку памяти.

# `pandas.to_numeric`  

Преобразует аргумент (скаляр, список, кортеж, одномерный массив, `Index` или `Series`) в числовой тип. Уже числовой `dtype` сохраняется; для прочих значений по умолчанию выбираются `int64` или `float64` (либо `uint64` для крупных положительных целых скаляров).

```python
import pandas as pd

s = pd.Series(["1.0", "2", -3])
pd.to_numeric(s)
# 0    1.0
# 1    2.0
# 2   -3.0
# dtype: float64

pd.to_numeric(pd.Series(["apple", "1.0", "2"]), errors="coerce")
# 0    NaN
# 1    1.0
# 2    2.0
# dtype: float64

```

---

## Параметры и поведение

* `arg` (скаляр, `list`, `tuple`, 1D-массив, `Index` или `Series`) — преобразуемый объект. Вложенные списки или неподдерживаемые типы (например, `dict`) вызывают `TypeError`.
* `errors` (`'raise'` или `'coerce'`, по умолчанию `'raise'`) — при `'raise'` выбрасывает `ValueError` на нечисловых значениях; при `'coerce'` заменяет нераспознанные значения на `NaN` (или `pd.NA` при заданном `dtype_backend`).
* `downcast` (`'integer'`, `'signed'`, `'unsigned'`, `'float'`, по умолчанию `None`) — приводит результат к наименьшему подходящему числовому типу (`int8+` для `'integer'`/`'signed'`, `uint8+` для `'unsigned'`, `float32+` для `'float'`), но только если целевой тип строго меньше текущего по размеру. Ошибки приведения при `downcast` не подавляются параметром `errors`.
* `dtype_backend` (`'numpy_nullable'` или `'pyarrow'`, добавлен в `2.0`) — выбирает бэкенд nullable-типов (`Int8`, `Float32`, `pd.NA` при `'coerce'` или бэкенд PyArrow; для скаляров при `'pyarrow'` возвращается Python-скаляр).

---

## Ограничения точности и возвращаемый тип

* **Крупные числа:** числа меньше `np.iinfo(np.int64).min` (`-9223372036854775808`) или больше `np.iinfo(np.uint64).max` (`18446744073709551615`) при хранении в `ndarray`/`Series` могут приводиться к `float` с потерей точности.
* **Тип результата:** сохраняет `Series` для `Series`, `Index` для `Index`, возвращает скаляр для скаляра (`np.int64`/`np.uint64`/`np.float64` или Python-скаляр при `dtype_backend="pyarrow"`), либо массив соответствующего бэкенда.

```python
# Downcast и работа с nullable-типами
s_int = pd.Series([1, 2, 3], dtype="Int64")
pd.to_numeric(s_int, downcast="integer")
# dtype: Int8

pd.to_numeric(["1", "2", "3"], downcast="unsigned")
# array([1, 2, 3], dtype=uint8)

```

---

## Связанные функции и методы

* **`DataFrame.astype()` / `ndarray.astype()**` — явное приведение к заданному `dtype`.
* **`pd.to_datetime()` / `pd.to_timedelta()**` — парсинг строк/значений в даты и временные интервалы.
* **`DataFrame.convert_dtypes()`** — автоматический перевод столбцов в подходящие nullable-типы.

# `pandas.Categorical`  

Представляет категориальную переменную с ограниченным набором допустимых значений (`categories`) и опциональным порядком (`ordered`). Все значения либо входят в `categories`, либо равны `NaN` (в `.codes` пропуски кодируются значением `-1`). Арифметические операции (сложение, деление и т. п.) не поддерживаются, а порядок задаётся списком категорий, а не лексикографически.

```python
import numpy as np
import pandas as pd

c = pd.Categorical(["a", "b", "c", "a"], categories=["c", "b", "a"], ordered=True)
c.categories
# Index(['c', 'b', 'a'], dtype='str')
c.codes
# array([2, 1, 0, 2], dtype=int8)
c.min()
# 'c'

```

---

## Параметры, атрибуты и ошибки

* **`values`** (массив/последовательность) — исходные значения. Если заданы `categories`, значения вне них превращаются в `NaN`.
* **`categories`** (`Index`-подобный объект уникальных значений, опционально) — задаёт набор категорий; при `None` берётся из уникальных элементов `values` (отсортированных при возможности, иначе в порядке появления).
* **`ordered`** (`bool`, по умолчанию `False`) — включает упорядоченность; при `ordered=True` поддерживаются сравнения, сортировка по порядку категорий и методы вроде `.min()` / `.max()`.
* **`dtype`** (`CategoricalDtype`, опционально) — готовый экземпляр `CategoricalDtype`.
* **`copy`** (`bool`, по умолчанию `True`) — копировать ли данные, если коды не изменились.
* **Атрибуты:** `.categories`, `.codes` (`NaN` обозначается кодом `-1`), `.ordered`, `.dtype`.
* **Исключения:** `ValueError` при некорректных категориях или присваивании значения вне `categories`; `TypeError` при `ordered=True` без `categories`, если значения нельзя отсортировать.

---

## Основные методы `Categorical`

* **Создание из кодов:** `Categorical.from_codes(codes, categories=None, ordered=None, dtype=None)`.
* **Управление упорядоченностью:** `.as_ordered()`, `.as_unordered()`.
* **Изменение набора и порядка категорий:** `.set_categories(...)`, `.rename_categories(...)`, `.reorder_categories(...)`, `.add_categories(...)`, `.remove_categories(...)`, `.remove_unused_categories()`.
* **Преобразования:** `.map(mapper, na_action=None)` — отображение категорий; `__array__(dtype=None, copy=None)` — интерфейс массива NumPy.

```python
c_na = pd.Categorical([1, 2, 3, 1, np.nan])
c_na.codes
# array([ 0,  1,  2,  0, -1], dtype=int8)

c_mod = pd.Categorical(["a", "b", "a"], categories=["a", "b", "c"])
c_mod.remove_unused_categories()
# Categories (2, str): ['a', 'b']

```

---

## Связанные классы

* **`CategoricalDtype`** — объект типа категориальных данных.
* **`CategoricalIndex`** — индекс на базе `Categorical`.

# Категориальные данные (`category`, `CategoricalDtype` и аксессор `.cat`)  

Тип `category` (аналог `factor` в R) хранит ограниченное число возможных значений (`categories`) в виде массива категорий и целочисленных кодов (`.codes`), указывающих на категорию. Пропуски в данных (`np.nan`, `None`) не входят в `categories` и кодируются индексом `-1`. Арифметические операции над категориальными значениями не поддерживаются, а порядок при сортировке и сравнениях задаётся порядком элементов в `categories`, а не лексикографически.

```python
import pandas as pd

s = pd.Series(["a", "b", "c", "a"], dtype="category")
s.cat.categories
# Index(['a', 'b', 'c'], dtype='str')
s.cat.ordered
# False

```

---

## Создание, `CategoricalDtype` и отличия от `factor` в R

* **Способы создания:** `dtype="category"` при создании `Series` или `DataFrame` (в `DataFrame` категории выводятся отдельно по каждому столбцу), `.astype("category")` или `CategoricalDtype(...)`, `pd.cut()`, а также передача объекта `pd.Categorical` или `pd.Categorical.from_codes(codes, categories=...)`.
* **Согласованность категорий между столбцами:** при передаче `CategoricalDtype(categories=..., ordered=...)` в `astype()` все столбцы получают единый набор и порядок категорий (для таблицы целиком категории можно собрать через `pd.unique(df.to_numpy().ravel())`).
* **Отличия от `factor` в R:** категории сохраняют исходный тип значений (не приводятся принудительно к строкам), при создании нет отдельного аргумента переименования меток (для этого используется `.cat.rename_categories()`), а неупорядоченный тип `category` по умолчанию не задаёт порядок (`ordered=False`).
* **Возврат к исходным данным и `.describe()`:** обратное приведение выполняется через `.astype(original_dtype)` или `np.asarray(s)`. Вызов `.describe()` для `category` возвращает `count`, `unique`, `top` и `freq` аналогично строковым данным.

```python
from pandas.api.types import CategoricalDtype

cat_type = CategoricalDtype(categories=["b", "c", "d"], ordered=True)
s_cat = pd.Series([None, "b", "c", None]).astype(cat_type)

# Равенство CategoricalDtype: при ordered=False порядок категорий не учитывается,
# но учитывается categories_dtype
CategoricalDtype(["a", "b"], ordered=False) == CategoricalDtype(["b", "a"], ordered=False)
# True

```

---

## Работа с категориями через аксессор `.cat`

* **`s.cat.categories` и `s.unique()`:** `.cat.categories` возвращает все объявленные категории в заданном порядке; `.unique()` возвращает только фактически присутствующие категории в порядке их первого появления.
* **Переименование и объединение:** `.cat.rename_categories(new_categories)` принимает список или словарь; категории должны быть уникальными и не содержать `NaN` (`ValueError`). Чтобы объединить несколько категорий в одну, сначала замените значения через `.replace(...)`, затем удалите неиспользуемые категории через `.cat.remove_unused_categories()`.
* **Добавление, удаление и замена шкалы:** `.cat.add_categories(...)` добавляет категории; `.cat.remove_categories(...)` удаляет их, заменяя соответствующие значения на `np.nan`; `.cat.remove_unused_categories()` убирает неиспользуемые категории; `.cat.set_categories(new_categories)` задаёт новый набор за один шаг (опущенные или несовпавшие по типу/написанию значения превращаются в `NaN`).

```python
s_mod = pd.Series(["one", "two", "four", "-"], dtype="category")
s_mod = s_mod.cat.set_categories(["one", "two", "three", "four"])
# '-' заменяется на NaN, так как отсутствует в новом списке категорий

s_merged = pd.Series(["a", "b", "c", "a"], dtype="category")
s_merged = s_merged.replace({"a": "b"}).cat.remove_unused_categories()

```
# Упорядочивание, сравнения, операции, индексация и объединение `category`  

Упорядоченные категориальные данные (`ordered=True`) определяют логический порядок сортировки, сравнений и экстремумов (`.min()`, `.max()`) по списку `categories`, а не по лексикографическому или числовому порядку значений. На неупорядоченных категориях (`ordered=False`) `.min()`, `.max()` и арифметические/медианные операции вызывают `TypeError`, но доступна сортировка по позициям категорий.

```python
import pandas as pd
from pandas.api.types import CategoricalDtype

s = pd.Series([1, 2, 3, 1], dtype="category").cat.set_categories([2, 3, 1], ordered=True)
s.sort_values()
# 1    2
# 2    3
# 0    1
# 3    1
# dtype: category
# Categories (3, int64): [2 < 3 < 1]

s.min(), s.max()
# (np.int64(2), np.int64(1))

```

---

## Сортировка, переупорядочивание и сравнения

* **Переключение порядка:** `.cat.as_ordered()` и `.cat.as_unordered()` возвращают новый объект (если не задано `inplace`).
* **`.cat.reorder_categories(new_categories, ordered=...)` vs `.cat.set_categories(...)`:** `reorder_categories()` требует точного совпадения множества категорий без добавления или удаления и меняет порядок сортировки, не переименовывая значения; `set_categories()` пересобирает набор категорий целиком.
* **Арифметика и агрегаты:** арифметические операции (`+`, `-`, `*`, `/`) и операции на их основе (например, `.median()` при чётной длине) для `Categorical` вызывают `TypeError`.
* **Правила сравнений:**
* Равенство (`==`, `!=`) работает со скаляром, последовательностью той же длины и другим `Categorical` (при `ordered=False` порядок категорий не учитывается).
* Порядковые сравнения (`>`, `>=`, `<`, `<=`) работают только со скаляром или с другим `Categorical` при `ordered=True` и одинаковых категориях; для сравнения значений с обычным массивом используйте `np.asarray(cat) > arr`.



```python
dfs = pd.DataFrame(
    {
        "A": pd.Categorical(list("bbeebbaa"), categories=["e", "a", "b"], ordered=True),
        "B": [1, 2, 1, 2, 2, 1, 2, 1],
    }
)
dfs.sort_values(by=["A", "B"])

```

---

## Операции, аксессоры `.str`/`.dt`, выборка и запись

* **Неиспользуемые категории в агрегатах:** `.value_counts()`, `.groupby(..., observed=False)` и `pd.pivot_table(..., observed=False)` включают категории, отсутствующие в выборке.
* **`.str` и `.dt`:** работают, если категории подходящего типа, и возвращают результат того же типа, что и для обычной `Series` соответствующего типа (вычисления идут по категориям, что может ускорять обработку при сильной повторяемости).
* **Индексация и запись:** срезы столбцов/таблицы (например, `df.loc["h":"j", "cats"]` или `df.iloc[2:4, :]`) сохраняют `category`; выбор одной строки (`df.loc["h", :]`) даёт `Series` с `dtype=object`, а одиночный элемент (`df.iat[0, 0]`) — само значение (для `Series` длины 1 с `category` передайте список `["h"]`). При записи через `.loc`/`.iloc` новое значение должно быть в `categories` и (при присваивании другого `Categorical`) совпадать по категориям. Полная замена столбца `df["cats"] = ...` пересчитывает `dtype` по присвоенному значению.

```python
str_cat = pd.Series(["a", "a", "b", "b"], dtype="category")
str_cat.str.contains("a")
# 0     True
# 1     True
# 2    False
# 3    False
# dtype: bool

# Сохранение category для одной строки через список меток
df_m = pd.DataFrame({"cats": str_cat}, index=list("abcd"))
df_m.loc[["a"], "cats"]
# a    a
# Name: cats, dtype: category
# Categories (2, str): ['a', 'b']

```

---

## Объединение (`concat`, `union_categoricals`) и ввод-вывод

* **`pd.concat()` и `union_categoricals()`:** при конкатенации категориальных объектов с одинаковыми категориями сохраняется `category`; при разных категориях по умолчанию тип выводится по значениям категорий (например, `str` или `float64`), если не передать `union_categories=True` или не вызвать `.astype("category")`. Функция `union_categoricals(to_union, sort_categories=False, ignore_order=False)` объединяет списки `Categorical`/`Series`/`CategoricalIndex` в `Categorical` и может перекодировать внутренние `.codes`.
* **CSV и SQL:** `to_csv()` и `to_sql()` не сохраняют метаданные `Categorical` и порядок категорий — при чтении (`read_csv()`) столбец нужно заново привести к `category` и задать `categories` (и при необходимости `ordered=True`).

```python
from pandas.api.types import union_categoricals

c1 = pd.Categorical(["b", "c"])
c2 = pd.Categorical(["a", "b"])
union_categoricals([c1, c2], sort_categories=True)
# ['b', 'c', 'a', 'b']
# Categories (3, str): ['a', 'b', 'c']

```
# Пропуски в `category`, отличия от `factor` в R, подводные камни и `CategoricalIndex`  

В `category` пропуски (`np.nan`) хранятся только в значениях (в `.cat.codes` им соответствует код `-1`) и не включаются в список категорий; стандартные методы `isna()`, `fillna()` и `dropna()` работают как обычно. Тип `category` не является нативным `np.dtype`, поэтому NumPy не распознаёт `'category'` напрямую, а память экономится сильнее всего при малой доле уникальных категорий относительно длины данных.

```python
import numpy as np
import pandas as pd

s = pd.Series(["a", "b", np.nan, "a"], dtype="category")
s.cat.codes
# 0    0
# 1    1
# 2   -1
# 3    0
# dtype: int8

pd.isna(s)
s.fillna("a")

```

---

## Пропуски и отличия от `factor` в R

* **Пропуски в `category`:** `NaN` не допускается в `categories`, но может быть значением (`codes == -1`); методы `isna()`, `fillna()`, `dropna()` работают штатно.
* **Отличия от `factor` в R:**
* категории в `pandas` могут иметь любой `dtype`, а не только строковый;
* метки нельзя задать/переименовать при создании — для этого служит `.cat.rename_categories(...)`;
* передача существующего категориального объекта в конструктор не удаляет неиспользуемые категории и сохраняет эквивалентность;
* `NaN` не входит в `categories`, но присутствует в значениях.



---

## Подводные камни (`Gotchas`)

* **Память:** объём `Categorical` пропорционален размеру/числу категорий плюс длине данных, а у `object` — размеру объектов, умноженному на длину данных. Если число категорий близко к длине последовательности, выигрыш в памяти уменьшается или исчезает.
* **Не является `np.dtype`:** `np.dtype("category")` и `np.dtype(categorical_dtype)` вызывают `TypeError` (сравнения вида `dtype == np.str_` работают). Проверить наличие категориального аксессора можно через `hasattr(s, "cat")`. Числовые функции NumPy (например, `np.sum(s)`) для `Categorical` вызывают `TypeError`, даже если категории числовые.
* **Поведение в `.apply()`:** в функциях, переданных в `.apply()`, `dtype` может приводиться к `object` (при пообъектном обходе строк/столбцов значения в строках возвращаются базовыми типами, а `NaN` сохраняются).

```python
s_obj = pd.Series(["foo", "bar"] * 1000, dtype="object")
s_cat = s_obj.astype("category")

s_obj.memory_usage(deep=True) > s_cat.memory_usage(deep=True)
# True

hasattr(s_cat, "cat")
# True

```

---

## `CategoricalIndex`

* **Назначение:** индекс на базе `Categorical`, удобный при большом числе повторяющихся меток и поддерживающий сортировку по порядку категорий через `.sort_index()`.

```python
cats = pd.Categorical([1, 2, 3, 4], categories=[4, 2, 3, 1])
df_ci = pd.DataFrame({"val": [4, 2, 3, 1]}, index=cats)
df_ci.index
# CategoricalIndex([1, 2, 3, 4], categories=[4, 2, 3, 1], ordered=False, dtype='category')

df_ci.sort_index()
#    val
# 4    1
# 2    2
# 3    3
# 1    4

```


### 15.10. IPython, Jupyter и сборщик мусора Python

# Встроенные магические команды IPython (часть 1: `%alias` — `%load`)  

Магические команды предоставляются ядром IPython (например, через префикс `%` для строковых команд и `%%` для ячеечных) и позволяют управлять оболочкой, переменными окружения, путями, отладкой, историей и настройками сессии. Пользовательские магические команды можно регистрировать в IPython.

```python
# Примеры строковых магических команд в IPython / Jupyter
%pwd
%env
%history -n 1-5

```

---

## Алиасы, переменные окружения, пути и режим работы сессии

* **`%alias [name cmd]`:** создаёт псевдоним для системной команды ОС (`%l` — вся строка аргументов, `%s` — отдельные параметры; `%l` и `%s` взаимоисключающие). Поддерживает раскрытие переменных Python через `$var` и переменных окружения оболочки через `$$var` (по правилам PEP-215). Имеет меньший приоритет, чем переменные Python и магические команды; без аргументов выводит таблицу алиасов.
* **`%alias_magic [-l] [-c] [-p PARAMS] name target`:** создаёт строковый (`-l` / `--line`), ячеечный (`-c` / `--cell`) или оба алиаса для существующей магической команды с опциональными предустановленными параметрами `-p`.
* **`%autoawait [mode]`:** управляет интеграцией `await` в интерактивном цикле (`off`/`false`, `on`/`true`, `asyncio`, `curio`, `trio`, `sync` — псевдосинхронный режим для `IPython.embed()`, либо имя/путь объекта-раннера).
* **`%autocall [0|1|2]`:** позволяет вызывать функции без скобок (`0` — выкл., `1` — умный режим при наличии аргументов, `2` — всегда); префикс `/` в начале строки вызывает первый токен как функцию даже при выключенном `autocall`.
* **`%automagic [on|off|1|0|True|False]`:** разрешает вызывать строковые магические команды без `%` (имеет наименьший приоритет при совпадении имён с переменными Python).
* **`%bookmark` / `%cd` / `%dhist` / `%dirs`:** управление закладками каталогов (`%bookmark <name> [dir]`, `-l`, `-d`, `-r`), переход по каталогам с ведением истории `_dh` (`%cd -`, `-%n`, `--foo`, `-b <bookmark>`, `-q`; `!cd` не меняет каталог текущей сессии), вывод истории каталогов (`%dhist [n] [n1 n2]`) и стека каталогов (`%dirs`).
* **`%doctest_mode` / `%colors` / `%conda`:** переключение режима, совместимого с `doctest` (приглашения `>>>`, режим исключений `Plain`, отключение красивого форматирования вывода), смена цветовой схемы (`%colors nocolor`) и запуск `conda` (`%conda install ...`).

```python
%alias_magic t timeit
%t -n1 pass

%cd -q ..
%dhist 5

```

---

## Трансформация кода, конфигурация, отладка, редакторы и история

* **`%code_wrap [--remove] [--list] [--list-all] [name]`:** задаёт трансформатор кода для последующего ввода (`__code__` — код, `__ret__` — значение последнего выражения).
* **`%config [Class[.trait=value]]`:** просматривает конфигурируемые классы/параметры и задаёт атрибуты (`trait`), разрешая значения и переменные из пространства имён пользователя.
* **`%debug [--breakpoint FILE:LINE] [statement ...]`:** запускает интерактивный отладчик в пост-мортем режиме по последнему исключению (без аргументов) или перед выполнением указанного кода с опциональной точкой останова. Для автоматического запуска при исключениях используется `%pdb`.
* **`%edit [options] [args]` (алиас `%ed`):** открывает внешний редактор (`$EDITOR`, `vi` или `notepad`, либо настроенный хук/`TerminalInteractiveShell.editor`) для файла, диапазона истории, строки, определения объекта или макроса; поддерживает `-n <строка>`, `-p` (повтор прошлых данных), `-r` (сырой ввод из истории) и `-x` (не выполнять сразу после выхода).
* **`%env [var [val]]`:** выводит все переменные окружения, читает значение `var` или задаёт его (`var val`, `var=val`, `var=$val` с подстановкой из Python при возможности).
* **`%gui [GUINAME]`:** включает или отключает интеграцию цикла событий GUI (`wx`, `qt`, `qt6`, `qt5`, `gtk`, `gtk3`, `gtk4`, `tk`, `osx`; без аргументов отключает). Создавать цикл событий вручную после активации не нужно.
* **`%history [options] [range ...]`:** выводит историю ввода (`_i<n>`) по диапазонам (`4`, `4-6`, `4-`, `243/1-5`, `~2/7`, `~8/1-~6/5`); поддерживает номера строк (`-n`), выводы (`-o`), приглашения `>>>` (`-p`), транслированный код (`-t`), запись в файл (`-f`, `-y`), поиск по шаблону (`-g`, `-u`) и последние `n` строк из всех сессий (`-l`).
* **`%killbgscripts` / `%load`:** завершает фоновые процессы, запущенные `%%script` и родственными командами; `%load` загружает код в текущий интерфейс.

```python
# Пример диапазонов истории и поиска в %history
%history -n ~2/1-5
%history -g "*groupby*" -u

```
# Встроенные магические команды IPython (часть 2: `%load` — `%recall`)  

Продолжение справочника по встроенным магическим командам IPython охватывает загрузку кода и расширений, логирование сессии, макросы, настройку визуализации/графиков, профилирование, инспекцию объектов и работу с историей команд.

```python
# Примеры загрузки кода, инспекции и профилирования в IPython
%load_ext autoreload
%pdef pd.DataFrame.merge
%prun -s cumulative sum(range(10_000))

```

---

## Загрузка кода, расширений, макросов и логирование сессии

* **`%load [options] source` (синоним `%loadpy`):** загружает код из файла, URL, диапазона истории, макроса или объекта пространства имён в текущий интерфейс (без аргументов — всю историю текущей сессии до текущего момента). Поддерживает `-r <lines>` (`x-y` или `x:y`, границы можно опускать), `-s <symbols>` (классы/функции из Python-исходника), `-y` (без подтверждения при объёме больше 200 000 символов) и `-n` (поиск в пространстве имён пользователя).
* **`%load_ext <module>`:** подключает расширение IPython по имени модуля.
* **`%logstart [-o|-r|-t|-q] [log_name [log_mode]]`, `%logoff`, `%logon`, `%logstate`, `%logstop`:** управление журналом сессии (по умолчанию `ipython_log.py` в режиме `rotate`; доступны режимы `append`, `backup`, `global`, `over`, `rotate`). Флаги: `-o` (логировать выводы с префиксом `#[Out]# `), `-r` (сырой ввод без трансформаций), `-t` (временные метки в комментариях), `-q` (тихий запуск). `%logoff` приостанавливает запись, `%logon` возобновляет, `%logstate` показывает статус, `%logstop` останавливает и закрывает файл лога.
* **`%macro [-r] [-q] name range ...`:** создаёт глобальную переменную-макрос из строк/диапазонов истории (или файлов/строк); при вызове по имени код выполняется сразу, а посмотреть текст макроса можно через `print(name)`.

```python
# Создание и просмотр макроса по номерам строк истории
%macro my_calc 1-3
print(my_calc)

```

---

## Пакетные менеджеры, графики, форматирование и директории

* **`%pip`, `%conda`, `%mamba`, `%micromamba`:** запуск соответствующих пакетных менеджеров внутри активного ядра.
* **`%matplotlib [-l] [gui]`:** включает интерактивную поддержку `matplotlib` без импорта символов в пользовательское пространство имён; `--list` выводит доступные бэкенды. Формат inline-графиков можно задать через `set_matplotlib_formats(...)`, а поведение `bbox_inches` — через `%config InlineBackend.print_figure_kwargs = ...`.
* **`%pprint`, `%precision [prec|fmt]`, `%page [-r] [OBJECT]`, `%notebook <filename>`, `%pastebin [-d DESC] [-e DAYS] [range]`:** управление красивым выводом и точностью чисел с плавающей точкой (при импортированном `numpy` целая точность обновляет и `np.set_printoptions`), вывод через пейджер (`_`, если объект не указан), экспорт истории в `.ipynb` и загрузка фрагмента/истории на `dpaste.com`.
* **`%pushd [dir]`, `%popd`, `%pwd`, `%lsmagic [-j]`, `%magic [-latex|-brief|-rest]`, `%quickref`, `%recall` (`%rep`):** работа со стеком каталогов (`pushd`/`popd`), текущий каталог (`pwd`), список магических команд (`lsmagic`, с `--json` для JSON-совместимого словаря), справка по системе магий и быстрая подстановка/повтор команд (`%recall` без аргументов подставляет строковое представление `_` в следующую строку ввода).

```python
%matplotlib inline
%precision 3
%pushd ..
%popd

```

---

## Профилирование, поиск и инспекция объектов

* **`%prun [options] statement` (и ячеечная форма `%%prun`):** профилирует выражение или блок кода через профилировщик Python без необходимости оборачивать код в функцию. Ключевые опции: `-l <limit>` (строка фильтрации имени функции, число строк или доля от `0` до `1`; опцию можно повторять), `-r` (вернуть объект `pstats.Stats`), `-s <key>` (сортировка по `calls`, `cumulative`, `file`, `module`, `pcalls`, `line`, `name`, `nfl`, `stdname`, `time`; по умолчанию `time`), `-T <file>` (сохранить текстовый отчёт), `-D <file>` (сохранить статистику `dump_stats`), `-q` (подавить вывод в пейджер). Для целых скриптов используется `%run -p`.
* **`%psearch [options] PATTERN [OBJECT TYPE]`:** поиск объектов по маске `*` в пространствах имён (`builtin`, `user`, `user_global`, `internal`, `alias`; по умолчанию `builtin` и `user`) и атрибутам. Поддерживает `-a` (включая имена с `_`), `-i`/`-c` (регистронезависимый/регистрозависимый поиск), `-s`/`-e NAMESPACE` (включить/исключить пространство имён) и `-l` (список типов объектов). Синонимы: `?` в начале или конце шаблона.
* **`%pdef`, `%pdoc`, `%pfile`, `%psource`, `%pinfo` (`?`), `%pinfo2` (`??`), `%pycat`:** вывод сигнатуры вызываемого объекта/конструктора, docstring, файла определения (или исходника файла/истории/макроса/URL с подсветкой синтаксиса для `%pycat`), исходного кода объекта и подробной справки.

```python
%psearch -e builtin *DataFrame*
%psource pd.Series.isin
%pycat -r 1-5

```
# Встроенные магические команды IPython (часть 3: `%recall` — `%whos`)  

Завершающая часть справочника по встроенным магическим командам IPython охватывает повтор и вызов команд из истории, обновление алиасов из `$PATH`, управление расширениями и пространством имён, запуск скриптов/файлов, перехват вывода оболочки, замеры времени и инспекцию переменных.

```python
# Примеры запуска скриптов, замеров времени и просмотра переменных
%run -t my_script.py
%timeit -n 100 sum(range(1000))
%whos DataFrame

```

---

## История, алиасы, расширения и сброс пространства имён

* **`%recall [45 | 1-4 | foo+bar]`:** подставляет строку истории (`45`), объединяет диапазон (`1-4`) в одну ячейку на следующем приглашении либо вычисляет выражение `foo+bar` / находит последнюю строку с этой подстрокой.
* **`%rehashx` и `%unalias <name>`:** обновляет таблицу алиасов по исполняемым файлам из `$PATH` (`os.X_OK` на POSIX или расширения из `win_exec_ext`, по умолчанию `exe|com|bat`, на Windows) и сбрасывает кэш модулей автодополнения; `%unalias` удаляет псевдоним.
* **`%reload_ext <module>` и `%unload_ext <module>`:** перезагружает расширение IPython или выгружает его (если модуль реализует `unload_ipython_extension`).
* **`%rerun [options] [range]`:** повторяет указанные строки истории или последнюю строку (`-l <n>` — последние `n` строк без текущей команды; `-g foo` — последняя строка с подстрокой `foo`).
* **`%reset [options] [targets]` и `%reset_selective [-f] <regex>`:** очищает пользовательское пространство имён (`-f` — без подтверждения, `-s` — мягкий сброс с сохранением истории, `--aggressive` — попытка выгрузить модули из `sys.modules`; цели `in`, `out`, `dhist`, `array`). `%reset_selective` удаляет только имена, совпадающие с регулярным выражением.

```python
%rerun -g "df."
%reset_selective -f ^tmp_

```

---

## Выполнение файлов, сохранение кода и команды оболочки

* **`%run [options] (-m mod | filename) [args]`:** запускает `.py`, `.ipy` или `.ipynb` (или модуль через `-m`) с передачей `args` в `sys.argv` и переносом определённых переменных в интерактивное пространство имён. Ключевые опции: `-n` (`__name__` равен имени файла без расширения вместо `'__main__'`), `-i` (выполнение в текущем пространстве имён IPython), `-e` (игнорировать `sys.exit()` / `SystemExit`), `-t` и `-N<N>` (замер CPU/системного времени и число прогонов), `-d` и `-b<N>` (запуск под `pdb` с точкой останова), `-p` (профилирование через `prun` без переноса переменных в пространство имён), `-G` (отключить раскрытие glob-шаблонов; на Windows для путей используйте двойные кавычки `"`).
* **`%save [-r] [-f] [-a] filename [history]`:** сохраняет диапазон истории, макрос или текущую историю в файл (по умолчанию добавляет `.py`, при `-r` — `.ipy`; `-f` перезаписывает без запроса, `-a` дописывает в конец).
* **`%sx <command>` / `%system <command>` (сокращение `!!`) и `%sc` (устаревший, предпочтительнее `var = !command`):** выполняют команду оболочки и возвращают результат (у `%sx`/`!!` — список строк с атрибутами `.l`/`.list`, `.n`/`.nlstr`, `.s`/`.spstr`, сохраняемый в `Out[N]` и `_N`).
* **`%uv pip install [pkgs]`:** запускает пакетный менеджер `uv` в текущем ядре.

```python
files = !ls -la
print(files.s)
%save -f session_backup.py 1-15

```

---

## Трассировки, замеры времени и обзор переменных

* **`%tb [Plain|Context|Verbose|Minimal]`:** выводит последнюю трассировку исключения с указанным или текущим уровнем подробности (см. `%xmode`).
* **`%time [--no-raise-error] <statement>` (и ячеечная `%%time`):** однократный замер CPU и wall-времени (а при компиляции дольше `0.1s` — дополнительно времени компиляции) с возвратом результата выражения; на Windows системное время равно `0`.
* **`%timeit [options] <statement>` (и ячеечная `%%timeit [setup_code]`):** многократный замер в циклах `-n<N>` и повторениях `-r<R>` (по умолчанию `7`); поддерживает `-t`, `-c`, точность `-p<P>` (по умолчанию `3`), `-q` (тихий режим), `-o` и `-v <V>` (возврат/сохранение `TimeitResult`). В `%%timeit` первая строка служит кодом подготовки (`setup`).
* **`%who [type ...]`, `%who_ls [type ...]` и `%whos [type ...]`:** выводят интерактивные пользовательские переменные (без внутренних имён IPython и элементов из конфига), отфильтрованные по именам типов (`int`, `str`, `DataFrame`, `Series` и др.): `%who` печатает имена, `%who_ls` возвращает отсортированный список строк, а `%whos` добавляет тип и краткую сводку (длину коллекций, `shape`/`dtype`/память для массивов и `shape` для `DataFrame`/`Series`).

```python
%%timeit -n 100 -r 5
x = [i * 2 for i in range(500)]
sum(x)

%whos int DataFrame

```
# Магические команды IPython (часть 4: `%xdel`, `%xmode` и ячеечные команды `%%...`)  

Завершающий блок охватывает глубокое удаление ссылок на объект (`%xdel`), режимы вывода исключений (`%xmode`) и ячеечные магические команды (`%%capture`, `%%html`, `%%javascript`/`%%js`, `%%latex`, `%%markdown`, `%%svg`, `%%writefile`, `%%script` и сокращения для интерпретаторов/оболочек).

```python
%%capture cap_out
print("stdout text")

cap_out.show()

```

---

## Удаление ссылок (`%xdel`) и режимы исключений (`%xmode`)

* **`%xdel [-n] <varname>`:** удаляет переменную и пытается очистить ссылки на объект из внутренних структур IPython и истории выводов (по умолчанию сверяя тождественность объекта в пользовательском пространстве имён; флаг `-n` удаляет указанное имя во всех пространствах имён без проверки тождественности).
* **`%xmode [Plain|Context|Verbose|Minimal|Docs|Doctest|--show|--hide]`:** переключает режим форматирования трассировок ошибок (без аргументов циклически перебирает режимы):
* `Plain` — трассировка в стандартном стиле Python;
* `Context` — строки контекста вокруг каждого кадра;
* `Verbose` — контекст плюс значения локальных переменных в кадрах;
* `Minimal` — только тип и сообщение об ошибке без трассировки;
* `Docs` — облегчённый вариант `Verbose` для запуска `doctest`;
* `Doctest` — заголовок, многоточие и строка исключения для вставки в `doctest`.
* В режиме `Verbose` флаги `--show` и `--hide` показывают или скрывают кадры с `__tracebackhide__ = True`.



---

## Перехват вывода, разметка и запись файлов в ячейках

* **`%%capture [--no-stderr] [--no-stdout] [--no-display] [output]`:** перехватывает `stdout`, `stderr` и вызовы `display()` ячейки в объект `CapturedIO` с атрибутами `.stdout`/`.stderr` и методом `.show()` / вызовом `output()` (если имя `output` не задано, вывод отбрасывается).
* **`%%html [--isolated]`:** рендерит ячейку как HTML (`--isolated` — внутри отдельного тега `<iframe>`).
* **`%%javascript` (синоним `%%js`), `%%latex`, `%%markdown`, `%%svg`:** выполняет JavaScript в клиенте (с IPython 8.0 `%%javascript`/`%%js` помечены к переводу на более гибкий механизм) либо рендерит тело ячейки как LaTeX (в Jupyter Notebook — в подмножестве MathJax), Markdown или SVG.
* **`%%writefile [-a] <filename>`:** записывает содержимое ячейки в файл (перезаписывает файл или дописывает в конец при `-a` / `--append`, создавая файл при необходимости).

```python
%%writefile sample_script.py
x = 42
print(x)

```

---

## Выполнение ячеек через внешние программы и оболочки (`%%script`)

* **`%%script [--no-raise-error] [--proc PROC] [--bg] [--err ERR] [--out OUT] <program> [args...]`:** запускает тело ячейки указанной программой как в shebang-строке. С версии IPython 9.0 прерывание выполнения без `--bg` поднимает исключение (если не передан `--no-raise-error`). Опции: `--no-raise-error` (не поднимать ошибку дополнительно к `stderr` при ненулевом коде возврата), `--bg` (фоновый запуск), `--proc PROC` (сохранить `Popen` при `--bg`), `--out OUT` и `--err ERR` (переменные для `stdout`/`stderr` или соответствующих каналов при `--bg`).
* **Ярлыки `%%script`:** `%%bash`, `%%sh`, `%%perl`, `%%pypy`, `%%python`, `%%python2`, `%%python3`, `%%ruby` запускают ячейку в подпроцессе соответствующей оболочки или интерпретатора.

```python
%%script bash --out sh_out
for i in 1 2 3; do
  echo "item $i"
done

```
# Модуль `gc` — интерфейс сборщика мусора Python  

Модуль `gc` управляет циклическим сборщиком мусора, дополняющим подсчёт ссылок в Python: позволяет включать/отключать сборку (`enable()`, `disable()`, `isenabled()`), запускать её вручную (`collect()`), настраивать пороги поколений (`set_threshold()`, `get_threshold()`, `get_count()`), исследовать ссылки и объекты для отладки, замораживать объекты при `fork()` (`freeze()`, `unfreeze()`, `get_freeze_count()`) и задавать флаги диагностики (`set_debug()`, `get_debug()`).

```python
import gc

gc.isenabled()
gc.get_threshold()
gc.get_count()
gc.collect(generation=2)

```

---

## Управление сборкой, поколениями и порогами

* **`gc.enable()`, `gc.disable()`, `gc.isenabled()`:** включают автоматическую сборку мусора, отключают её (допустимо, если программа не создаёт циклических ссылок) или проверяют текущее состояние.
* **`gc.collect(generation=2)`:** запускает сборку для поколения `0..2` (по умолчанию `2` — полная сборка; неверный номер вызывает `ValueError`). Возвращает сумму собранных и несобранных объектов; при `generation=2` очищаются свободные списки некоторых встроенных типов (не обязательно все элементы, например у `float`). Поведение при вызове во время уже идущей сборки не определено. В версии `3.14` для `generation=1` задавался инкрементальный режим, а в `3.14.5` возвращена сборка среднего поколения (`1`).
* **`gc.set_threshold(threshold0[, threshold1[, threshold2]])` и `gc.get_threshold()`:** задают и читают пороги числа «аллокаций минус освобождений» для трёх поколений (новые объекты попадают в поколение `0`, пережившие сборку — в следующее, в поколении `2` остаются; `threshold0 = 0` отключает сборку). В `3.14` `threshold2` игнорировался, а в `3.14.5` поведение `3.13` восстановлено.
* **`gc.get_count()`:** возвращает кортеж текущих счётчиков `(count0, count1, count2)`.

---

## Инспекция объектов, ссылок, финализация и заморозка (`fork`)

* **`gc.get_objects(generation=None)`:** возвращает список отслеживаемых объектов (исключая сам возвращаемый список), опционально ограничиваясь указанным поколением. Вызывает аудит-событие `gc.get_objects`; объекты могут находиться в незавершённом состоянии, поэтому метод предназначен для отладки.
* **`gc.get_referrers(*objs)` и `gc.get_referents(*objs)`:** возвращают контейнеры с поддержкой GC, прямо ссылающиеся на `objs` (включая ещё не собранные циклические объекты, если предварительно не вызвать `gc.collect()`), либо объекты, которые `objs` обходят через `tp_traverse`. Вызывают аудит-события `gc.get_referrers` и `gc.get_referents`; применять рекомендуется для отладки.
* **`gc.is_tracked(obj)` и `gc.is_finalized(obj)`:** проверяют, отслеживается ли объект сборщиком (атомарные типы и некоторые простые словари могут не отслеживаться) и был ли объект уже финализирован сборщиком.
* **`gc.freeze()`, `gc.unfreeze()`, `gc.get_freeze_count()`:** переносят отслеживаемые объекты в постоянное поколение, исключая их из будущих сборок (полезно перед `fork()` без `exec()`, чтобы снизить copy-on-write в дочерних процессах: `gc.disable()` в родителе -> `gc.freeze()` перед `fork()` -> `gc.enable()` в дочернем процессе), возвращают их в старшее поколение или узнают их число.

```python
gc.is_tracked({"a": 1})
# True
gc.get_freeze_count()

```

---

## Статистика, коллбэки, `gc.garbage` и флаги отладки

* **`gc.get_stats()`:** возвращает список из трёх словарей статистики по поколениям с момента запуска интерпретатора: `collections`, `collected`, `uncollectable`, а с версии `3.15` также `candidates` и `duration` (в секундах).
* **`gc.callbacks`:** список функций вида `callback(phase, info)`, вызываемых до (`phase == "start"`) и после (`phase == "stop"`) сборки. В `info` входят `"generation"`, а при `"stop"` — `"collected"`, `"uncollectable"` и с версии `3.15` `"candidates"` и `"duration"`.
* **`gc.garbage`:** список недостижимых, но не освобождённых объектов (переменную не следует перепривязывать, допустимо изменять содержимое). Благодаря PEP 442 (с версии `3.4`) объекты с `__del__()` обычно не попадают в `gc.garbage`, кроме случаев с ненулевым `tp_del` в C-расширениях или включённого `DEBUG_SAVEALL`; при непустом `gc.garbage` при завершении интерпретатора выдаётся `ResourceWarning`.
* **`gc.set_debug(flags)` и `gc.get_debug()`:** задают и читают битовую маску флагов отладки (вывод идёт в `sys.stderr`): `gc.DEBUG_STATS`, `gc.DEBUG_COLLECTABLE`, `gc.DEBUG_UNCOLLECTABLE` (с версии `3.2` при непустом `gc.garbage` при выходе также печатает его содержимое), `gc.DEBUG_SAVEALL` и составной `gc.DEBUG_LEAK` (`DEBUG_COLLECTABLE | DEBUG_UNCOLLECTABLE | DEBUG_SAVEALL`).

```python
def on_gc(phase, info):
    if phase == "stop":
        print(info["generation"], info["collected"], info.get("duration"))

gc.callbacks.append(on_gc)

```


---

## Примечания по версиям и точности

- В исходном материале встречаются особенности pandas 3.x, включая разрешение datetime и Copy-on-Write. Некоторые параметры и псевдонимы частот менялись между версиями; если пример не запускается, сверяйте сигнатуру с документацией установленной версии (`help(pd.read_csv)` или `pd.__version__`).
- В нескольких местах исходника намеренно сохранены подробные повторяющиеся справочные фрагменты: они содержат разные примеры и пояснения.
- Сигнатуры в основной части — учебные шаблоны, а не обещание, что все аргументы доступны во всех версиях.
- Официальная документация: https://pandas.pydata.org/docs/ и https://numpy.org/doc/stable/.
