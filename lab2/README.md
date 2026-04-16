# Лабораторна робота №2

## Тема
Проста підготовка зображення до розпізнавання (MNIST + фото рукописних цифр).

## Що реалізовано
- базова модель з ЛР1 (MLP) для розпізнавання цифр;
- нормалізація фото до формату MNIST (`28x28`, цифра по центру);
- очистка шуму за моделлю ROF (TV-denoising, алгоритм Chambolle);
- серія розпізнавань при різних кутах обертання з вибором найімовірнішого результату.

## Структура
- `mnist_lab2.py` — тренування моделі і розпізнавання фото;
- `requirements.txt` — залежності;
- `data/mnist.npz` — MNIST (створюється автоматично при першому запуску);
- `models/mnist_mlp_lab2.npz` — збережені ваги;
- `results/` — графіки, проміжні кроки preprocessing, звіти по прогнозах.

## Встановлення
```bash
cd /Users/admin/Desktop/labs/images_ai/lab2
python3 -m pip install -r requirements.txt
```

## 1) Тільки тренування моделі
```bash
python3 mnist_lab2.py --train --epochs 10 --batch-size 128 --learning-rate 0.08 --hidden-size 128
```

## 2) Тренування + розпізнавання фотографій
Поклади фото рукописних цифр у папку `photos/`, потім:
```bash
python3 mnist_lab2.py --train --input photos --epochs 10 --batch-size 128 --learning-rate 0.08 --hidden-size 128
```

## 3) Тільки розпізнавання (без повторного тренування)
```bash
python3 mnist_lab2.py --input photos
```
Якщо ваги відсутні, скрипт автоматично натренує модель.

## Ключові параметри
- `--rof-weight` (default `0.12`) — сила ROF-денойзингу;
- `--rof-iterations` (default `70`) — кількість ітерацій ROF;
- `--angle-min`, `--angle-max`, `--angle-step` — діапазон і крок обертання перед розпізнаванням.

Приклад:
```bash
python3 mnist_lab2.py --input photos --angle-min -35 --angle-max 35 --angle-step 2
```

## Які файли створюються в `results/`
- `training_history.png` — графіки втрат/точності під час тренування;
- `training_metrics.txt` — фінальні метрики на тесті MNIST;
- `summary.txt` — коротке зведення по всіх фото;
- `results/<ім'я_фото>/preprocess_steps.png` — етапи підготовки зображення;
- `results/<ім'я_фото>/rotation_sweep.png` — топ-варіанти після обертання;
- `results/<ім'я_фото>/prediction.txt` — детальний звіт (кут, цифра, ймовірність);
- `results/<ім'я_фото>/best_rotation.png` — зображення з найкращим кутом.

## Приклад фактичного запуску
Тренування:
```bash
python3 mnist_lab2.py --train --epochs 10 --batch-size 128 --learning-rate 0.08 --hidden-size 128
```

Отримано:
- `Final test loss: 0.114147`
- `Final test accuracy: 0.966800` (96.68%)

Розпізнавання тестового фото:
```bash
python3 mnist_lab2.py --input photos --angle-min -35 --angle-max 35 --angle-step 2
```

Отримано:
- `demo_digit_label_7.png: predicted=7, confidence=0.9991, best_angle=-5.0`
