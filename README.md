# Анализ медицинских изображений для мониторинга COVID-19

Финальная работа по предмету «Инфраструктура больших данных».
Проект разбирает датасет снимков (`metadata.csv`) с помощью **PySpark**: очистка
данных, SQL-аналитика, UDF, сохранение в Parquet и визуализация (matplotlib).

Основной файл — ноутбук `analysis.ipynb`. 

## Требования

- **Python 3.13+** (окружение проекта собрано на Python 3.14).
- **Java (JDK) 17** — необходима для работы Spark. Проверить:
  ```bash
  java -version
  ```
  Должно быть `17.x`. Если Java не установлена:
  ```bash
  sudo apt install openjdk-17-jdk
  ```
- Файл данных `metadata.csv` в корне проекта (уже присутствует).


## Установка через Git

```
git clone https://github.com/learn2pr0ge/bigdata
cd bigdata

```

## Установка окружения

Из каталога проекта (`bigdata/`):

```bash
# 1. Создать виртуальное окружение
python3 -m venv venvb

# 2. Активировать его
source venvb/bin/activate        # Linux / macOS
# venvb\Scripts\activate         # Windows

# 3. Установить зависимости
pip install -r requirements.txt
```


## Запуск в PyCharm (основной сценарий)

1. **Указать интерпретатор проекта**:
   `File → Settings → Project → Python Interpreter → Add Interpreter →
   Existing` и выбрать:
   ```
   <путь к проекту>/bigdata/venvb/bin/python
   ```
2. Открыть `analysis.ipynb`. Если PyCharm покажет баннер
   *«Install jupyter package»* — нажать **Install** (или это уже установлено
   после `pip install -r requirements.txt`).
3. В правом верхнем углу ноутбука выбрать **Jupyter server: Managed** и kernel
   на базе `venvb`.
4. Нажать **Run All** (или запускать ячейки по порядку сверху вниз).

Ячейки нужно выполнять последовательно: переменные (`spark`, `metadata`,
`raw_data` и т.д.) создаются в предыдущих ячейках.

## Альтернативный запуск

**Jupyter Lab/Notebook из терминала** (окружение активировано):

```bash
jupyter lab            # или: jupyter notebook
```

**Выполнить весь ноутбук из консоли** (без интерфейса):

```bash
jupyter nbconvert --to notebook --execute analysis.ipynb --output analysis_executed.ipynb
```

**Запуск скрипта** (эквивалент ноутбука):

```bash
python analysis.py
```

*Презентацию проекта можете найти в файле presentation.pdf*

## Структура проекта

```
bigdata/
├── analysis.ipynb        # основной ноутбук с анализом
├── metadata.csv          # исходные данные
├── requirements.txt      # зависимости окружения
├── presentation.pdf      # Презентация решения
```

