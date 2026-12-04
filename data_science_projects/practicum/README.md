# Валерий Ходов · аналитика данных и машинное обучение

Работаю с задачами, где анализ должен помочь принять решение. Проверяю продуктовые гипотезы, сравниваю модели с бейзлайнами и отдельно разбираю, какие выводы позволяют сделать данные. Ищу первую стажировку в аналитике данных, Data Science или ML Engineering. Мне интересно, как применять AI-агентов в аналитике и проверять качество их работы.

## С чего начать

- [GoFast · экономика подписки](gofast-scooter-analytics/README.md). Объединил поездки, профили и тарифы, посчитал выручку и использовал одну строку на пользователя в каждой проверке, чтобы учесть повторные поездки. **Подписчики приносят в среднем 358,8 ₽ за активный месяц против 321,7 ₽.** [Ноутбук](gofast-scooter-analytics/analysis.ipynb)
- [Телеком · прогноз оттока](telecom-churn-prediction/README.md). Объединил четыре SQL-таблицы, проверил чувствительность качества к способу расчёта стажа и сравнил модели с бейзлайном. **ROC-AUC 0,8244, 78% ушедших найдено при охвате 37% тестовой базы.** [Ноутбук](telecom-churn-prediction/analysis.ipynb)
- [Такси · почасовой прогноз спроса](taxi-demand-forecast/README.md). Сравнил регрессию и бустинг с наивными моделями. Построил лаги и скользящие признаки из прошлых часов, сохранил хронологию при разбиении. **RMSE 42,04 против 57,94 у лучшего наивного прогноза.** [Ноутбук](taxi-demand-forecast/analysis.ipynb)
- [HR · удовлетворённость и увольнения](hr-satisfaction-attrition/README.md). Сравнил модели с простыми бейзлайнами и проверил раздельность обучающих выборок по ID перед добавлением прогнозной удовлетворённости во вторую модель. **SMAPE 10,9% для удовлетворённости, ROC-AUC 0,93 для увольнений.** [Ноутбук](hr-satisfaction-attrition/analysis.ipynb)
- [Выбор региона для нефтедобычи](oil-well-selection/README.md). Обучил отдельные модели запасов, ранжировал скважины и применил бутстрап к стратегии отбора с бюджетным ограничением. **Около 452 млн ₽ ожидаемой прибыли, 1,5% риск убытка для выбранного региона.** [Ноутбук](oil-well-selection/analysis.ipynb)

## Полный каталог

- [Возраст по фото · ResNet50](age-estimation/README.md) · [ноутбук](age-estimation/analysis.ipynb)
- [Просрочки по кредитам](borrower-default-analysis/README.md) · [ноутбук](borrower-default-analysis/analysis.ipynb)
- [«В один клик» · снижение покупательской активности](customer-activity/README.md) · [ноутбук](customer-activity/analysis.ipynb)
- [Отбор молочного стада](dairy-herd-selection/README.md) · [ноутбук](dairy-herd-selection/analysis.ipynb)
- [GoFast · экономика подписки](gofast-scooter-analytics/README.md) · [ноутбук](gofast-scooter-analytics/analysis.ipynb)
- [Риск инфаркта · учебный кейс](heart-attack-risk/README.md) · [ноутбук](heart-attack-risk/analysis.ipynb)
- [HR · удовлетворённость и увольнения](hr-satisfaction-attrition/README.md) · [ноутбук](hr-satisfaction-attrition/analysis.ipynb)
- [Маркетинг · вероятность покупки](marketing-purchase-propensity/README.md) · [ноутбук](marketing-purchase-propensity/analysis.ipynb)
- [Музыкальные привычки Москвы и Петербурга](music-listening/README.md) · [ноутбук](music-listening/analysis.ipynb)
- [Выбор региона для нефтедобычи](oil-well-selection/README.md) · [ноутбук](oil-well-selection/analysis.ipynb)
- [Цены на квартиры в Петербурге и области](real-estate-prices/README.md) · [ноутбук](real-estate-prices/analysis.ipynb)
- [ДТП · риск виновности](road-accident-risk/README.md) · [ноутбук](road-accident-risk/analysis.ipynb)
- [Российский кинопрокат и господдержка](russian-film-market/README.md) · [ноутбук](russian-film-market/analysis.ipynb)
- [Spark MLlib · стоимость жилья в Калифорнии](spark-housing-prices/README.md) · [ноутбук](spark-housing-prices/analysis.ipynb)
- [Температура звёзд · PyTorch](stellar-temperature/README.md) · [ноутбук](stellar-temperature/analysis.ipynb)
- [Такси · почасовой прогноз спроса](taxi-demand-forecast/README.md) · [ноутбук](taxi-demand-forecast/analysis.ipynb)
- [Телеком · прогноз оттока](telecom-churn-prediction/README.md) · [ноутбук](telecom-churn-prediction/analysis.ipynb)
- [Поиск изображений по тексту](text-image-search/README.md) · [ноутбук](text-image-search/analysis.ipynb)
- [Модерация · токсичные комментарии](toxic-comments/README.md) · [ноутбук](toxic-comments/analysis.ipynb)
- [Оценка стоимости автомобилей](used-car-prices/README.md) · [ноутбук](used-car-prices/analysis.ipynb)

## Суммарный стек

| Область | Технологии |
| --- | --- |
| Языки | Python, SQL |
| Анализ данных и статистика | pandas, NumPy, SciPy, statsmodels, Phi_K |
| Базы данных | PostgreSQL, SQLite, SQLAlchemy, psycopg2 (`psycopg2-binary`) |
| Обработка данных в Spark | Apache Spark, PySpark, Spark MLlib |
| Машинное обучение | scikit-learn, CatBoost, LightGBM, XGBoost |
| Подбор гиперпараметров и интерпретация | Optuna, SHAP |
| Нейросети | PyTorch, TorchVision, TensorFlow, Keras |
| NLP и компьютерное зрение | TF-IDF, Sentence Transformers (all-MiniLM-L6-v2), ResNet50, Pillow, WordCloud |
| Визуализация | Matplotlib, seaborn, Plotly |
| Среда запуска и работа с моделями | JupyterLab, IPython, joblib, Java для PySpark |

Модули стандартной библиотеки Python, импортированные в ноутбуках: `ast`, `collections`, `importlib`, `math`, `os`, `pathlib`, `random`, `re`, `time`, `unicodedata`, `warnings`.