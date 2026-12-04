# Дані

Файли даних не зберігаються в репозиторії через розмір (~120 МБ). Щоб перезапустити ноутбуки, завантажте їх у цю папку під вказаними іменами.

| Файл | Датасет | Джерело | Де використовується |
|---|---|---|---|
| `RT_IOT2022.csv` | RT-IoT2022 (123 117 потоків, 85 колонок) | https://archive.ics.uci.edu/dataset/942/rt-iot2022 (архів містить файл `RT_IOT2022`, перейменувати на `.csv`) | Лабораторна, ПЗ5, ПЗ8 |
| `Phishing_Email.csv` | Phishing Email Dataset (18 650 листів) | https://huggingface.co/datasets/zefang-liu/phishing-email-dataset | Лабораторна, ПЗ7 |
| `log2.csv` | Internet Firewall Data (65 532 сесії) | https://archive.ics.uci.edu/dataset/542/internet+firewall+data | ПЗ1, ПЗ2, ПЗ3, ПЗ5 |
| `SMSSpamCollection.tsv` | SMS Spam Collection (5 574 SMS) | https://archive.ics.uci.edu/dataset/228/sms+spam+collection (файл `SMSSpamCollection`) | ПЗ4, ПЗ6, ПЗ7 |
| `mnist.npz` | MNIST, 70 000 зображень 28×28 | OpenML `mnist_784`: `sklearn.datasets.fetch_openml("mnist_784")`, збережено як `np.savez_compressed("mnist.npz", X=X.astype(np.uint8), y=y.astype(np.int64))` | ПЗ5, ПЗ6, ПЗ8 |
