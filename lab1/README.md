# Лабораторна робота №1

## Тема
Розпізнавання рукописних цифр за набором даних MNIST.

## Що реалізовано
- завантаження набору даних MNIST (`mnist.npz`);
- поділ даних на навчальну і тестову вибірки (стратифіковано за класами);
- нейронна мережа (MLP) на Python/NumPy:
  - вхід: `784`,
  - прихований шар: `128`, `ReLU`,
  - вихід: `10`, `Softmax`;
- навчання нейромережі методом мінібатч-градієнтного спуску;
- оцінка якості на тестовій вибірці (`loss`, `accuracy`);
- візуалізація:
  - графік навчання (`loss`/`accuracy`);
  - матриця помилок;
  - приклади помилково класифікованих цифр.

## Вимоги
- Python 3.10+ (перевірено на 3.12)
- пакети з `requirements.txt`

## Запуск
```bash
cd /Users/admin/Desktop/labs/images_ai/lab1
python3 -m pip install -r requirements.txt
python3 mnist_lab1.py --epochs 10 --batch-size 128 --learning-rate 0.08 --hidden-size 128
```

Для швидкої перевірки скрипта:
```bash
python3 mnist_lab1.py --epochs 2 --max-samples 12000
```

## Результати
Після запуску файли зберігаються у папку `results/`:
- `metrics.txt` — фінальні метрики моделі;
- `training_history.png` — графіки `loss` та `accuracy`;
- `confusion_matrix.png` — матриця помилок;
- `misclassified_examples.png` — приклади помилок класифікації.

### Приклад фактичного запуску
Команда:
```bash
python3 mnist_lab1.py --epochs 5 --batch-size 128 --learning-rate 0.08 --hidden-size 128
```

Отримані метрики:
- `Final test loss: 0.185716`
- `Final test accuracy: 0.946432` (94.64%)

## Примітка
Якщо автоматичне завантаження MNIST не спрацює через обмеження мережі, поклади файл `mnist.npz` вручну в `data/mnist.npz` і повтори запуск.
