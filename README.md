# MLflow Demo Project

Небольшой демонстрационный проект, показывающий базовую работу с MLflow:

- логирование параметров
- логирование метрик
- сохранение артефактов (например, графиков)
- просмотр результатов через MLflow UI

## 📦 Требования

- Python 3.8+
- pip / venv

---

## 🚀 Быстрый старт

### 1. Клонировать проект

```bash
git clone <your-repo-url>
cd <project-folder>
```

### 2. Создать и активировать виртуальное окружение

#### Linux / macOS:

```bash
python3 -m venv venv
source venv/bin/activate
```

#### Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Установить зависимости

```bash
pip install -r requirements.txt
```

### 4. Запустить MLflow сервер

```bash
mlflow ui
```

После запуска открыть в браузере:

```bash
http://localhost:5000
```

### 5. Запустить Jupyter Notebook

Открыть файл:

```
main.ipynb
```

и запустить все ячейки.