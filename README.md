# Data Parser — сбор данных на Python

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Requests](https://img.shields.io/badge/Requests-2.x-2A6DB2)](https://requests.readthedocs.io/)
[![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup4-4.x-6B8E23)](https://www.crummy.com/software/BeautifulSoup/)

Учебный проект по веб-скрапингу: два парсера на Python получают данные из разных источников — **JSON API** и **HTML-страницы** — и приводят их к единому виду (список словарей).

## Задача

Научиться работать с внешними источниками данных: делать HTTP-запросы, разбирать JSON, искать нужные элементы в HTML через `BeautifulSoup`, вытаскивать числа регулярными выражениями и обрабатывать ошибки сети.

## Что реализовано

| Функция | Источник | Что делает |
| --- | --- | --- |
| `parsing_przk()` | JSON API `https://przk.kg/api/news?lang=ru` | получает список новостей, возвращает `id` и `title` каждой |
| `parsing_enter()` | HTML-каталог `https://enter.kg/monitory_bishkek` | находит ссылки на карточки товаров (`href` заканчивается на `-detail`), извлекает названия и цены |
| `get_data_przk(data)` | — | преобразует ответ API в компактный список словарей |
| `get_data_enter(html)` | — | парсит HTML: ссылки на товары + цены через регулярное выражение `Цена:([\d\s]+?)Сом` |
| `get_json()` / `get_html()` | — | HTTP-запросы через `requests` с таймаутом 15 секунд |

Дополнительно:

- проверка HTTP-статуса: при ответе не 200 выбрасывается понятное исключение с кодом ошибки;
- цены очищаются от пробелов и преобразуются в `int`;
- при запуске файла как скрипта (`python main.py`) выводятся первые три результата каждого парсера — удобно быстро проверить работоспособность.

## Пример вывода

Реальный запуск `python main.py` (полностью — в [`output.txt`](output.txt)):

```text
PRZK — последние новости:
[
  {
    "id": 13,
    "title": "Профсоюз работников здравоохранения Кыргызстана на международной конференции в Монголии поднял вопрос защиты медиков от насилия"
  },
  {
    "id": 4,
    "title": "Председатель ЦК ПРЗК Каарманбек Байдавлетов принял участие в заседнии совета ВКП в Душанбе"
  },
  {
    "id": 16,
    "title": "Права молодых работников"
  }
]

enter.kg — первые товары раздела «Мониторы»:
[
  { "title": "Блок питания импульсный DC 14V 3A ...", "price": 1085 },
  { "title": "UNIVIEW 18,5\" MW3218-L ...", "price": 4877 },
  { "title": "UNIVIEW 19,5\" MW3219-L ...", "price": 5425 }
]
```

При полной проверке функций `parsing_przk()` и `parsing_enter()` (без среза `[:3]`) получено **16 новостей** и **100 товаров**.

> Парсеры зависят от вёрстки и API сторонних сайтов. Если источник изменит разметку или структуру ответа, селекторы и регулярное выражение нужно будет обновить.

## Структура

```text
data-parser/
├── main.py          # оба парсера и CLI-запуск
├── output.txt       # реальный вывод последнего запуска
├── requirements.txt
└── README.md
```

## Запуск

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt

python main.py
```

Если в консоли Windows русский текст отображается некорректно, включите UTF-8:

```powershell
$env:PYTHONIOENCODING = "utf-8"
chcp 65001
python main.py
```

(В самом скрипте для этого уже вызывается `sys.stdout.reconfigure(encoding="utf-8")`.)

### Использование как модуля

```python
from main import parsing_przk, parsing_enter

news = parsing_przk()
print(len(news), news[0])       # 16 {'id': 13, 'title': '...'}

monitors = parsing_enter()
print(len(monitors), monitors[0])  # 100 {'title': '...', 'price': 1085}
```

## Чему я научилась

- различать источники данных: JSON API и HTML-страницы;
- делать GET-запросы с параметрами и заголовками через `requests`, задавать `timeout`;
- искать элементы по атрибутам через `BeautifulSoup.find_all`;
- извлекать и преобразовывать числа регулярными выражениями (`re.findall`);
- обрабатывать ошибочные HTTP-статусы и проектировать простой интерфейс функций;
- оформлять CLI-запуск и документацию к проекту.

## Связанные репозитории

- [`imanl-afk/OOP`](https://github.com/imanl-afk/OOP) — учебный репозиторий с игрой и парсером.
- [`imanl-afk/space-shooter`](https://github.com/imanl-afk/space-shooter) — игра Space Shooter на Pygame (отдельный проект).
- [Портфолио](https://imanl-afk.github.io) · [GitHub](https://github.com/imanl-afk)

---

**Автор:** Лаура Иман · МУЦА · 1 курс · «Информационные технологии»
