# Проверка статистических гипотез

Домашнее задание по курсу «Python для анализа данных».

- `hypothesis_testing.ipynb` — блокнот со всеми выполненными ячейками
- `hypothesis_testing.html` — тот же блокнот в HTML
- `data/salary_data.csv` — исходные данные (Salary Data)

Проверки:
1. Зарплата бакалавров и магистров: критерий Манна — Уитни, p ≈ 1.7e-19, H₀ отвергнута.
2. Зарплата мужчин и женщин: критерий Манна — Уитни, p ≈ 0.23, H₀ не отвергнута.

Запуск:
```bash
pip install -r requirements.txt
jupyter notebook hypothesis_testing.ipynb
```
