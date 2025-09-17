# Обзор проекта
В данном проекте были решены задачи по исследованию мобильного приложения компании, разрабатывающей игры. Работа выполнена на **Python** с использованием **Jupyter Notebook**.

<hr>

### **Задача 1** - **Retention анализ**
Написана функция для расчёта удержания игроков по дням от даты регистрации. Данные включают:

* reg_data (~1 млн строк): время регистрации и uid

* auth_data (~1 млн строк): время авторизации и uid

Получена когортная таблица размером 235×5916 (когорты с 1998-11 по 2020-09). Для большинства когорт Day 0 = 100%, затем удержание снижается. По когортам 2020 года: Day 1 ≈ 2%, Day 7 ≈ 7%.

### **Задача 2** - **A/B тестирование**
Анализ результатов A/B теста с различными акционными предложениями (404 770 пользователей). Основные метрики:

* Control группа (a): CR = 0.95%, ARPU = 25.41, ARPPU = 2664.00

* Test группа (b): CR = 0.89%, ARPU = 26.75, ARPPU = 3003.66

Статистические тесты показали значимое снижение конверсии в тестовой группе (p = 0.035), но незначимые различия в ARPU и ARPPU.

### **Задача 3** - **Метрики игровых событий**
Разработаны метрики для оценки тематических событий и механики возврата на уровни:

* Participation Rate, Completion Rate, Event Revenue

* Event Retention, Cross-Event Participation

* Rollback Count/Rate, Post-Rollback Retention

### **Реализация проекта**:
* Предварительный анализ и предобработка данных

* Использование API для загрузки датасетов

* Расчёт продуктовых метрик (CR, ARPPU, ARPU)

* Статистические тесты (Z-test, T-test, тест Шапиро-Уилка)

* Визуализация результатов с помощью matplotlib и seaborn

Технологии: 
  ![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
  ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
  ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
  ![SciPy](https://img.shields.io/badge/SciPy-%230C55A5.svg?style=for-the-badge&logo=scipy&logoColor=%white)
  ![Jupyter](https://img.shields.io/badge/Jupyter_Notebook-%23F37626.svg?style=for-the-badge&logo=jupyter&logoColor=white)
  

### **Ключевые результаты**:
Выявлены паттерны удержания по когортам, проанализирована эффективность A/B теста, предложены комплексные метрики для игровых событий.
