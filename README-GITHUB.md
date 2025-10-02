# TechVista Electronics - Демонстрационная база знаний для RAG

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Version](https://img.shields.io/badge/version-1.0.0-green.svg)
![Language](https://img.shields.io/badge/language-Russian-red.svg)

Полная демонстрационная база знаний вымышленной компании **TechVista Electronics** для тестирования и демонстрации возможностей RAG (Retrieval-Augmented Generation) систем.

## 📋 Описание

Это реалистичный набор данных, имитирующий базу знаний реального ритейлера электроники. Включает текстовые документы (Markdown) и табличные данные (CSV) со сложными взаимосвязями между ними.

**Идеально подходит для:**
- Тестирования RAG систем (n8n, LangChain, LlamaIndex)
- Демонстрации возможностей векторных баз данных
- Обучения работе с гибридным поиском (векторный + SQL)
- Примеров кросс-документных запросов
- Разработки чат-ботов для поддержки клиентов

## 📁 Структура данных

### Текстовые документы (Markdown)

| Файл | Строк | Описание |
|------|-------|----------|
| `company-overview.md` | 388 | История компании, миссия, ценности, конкурентные преимущества |
| `product-catalog.md` | 125 | Каталог из 15 товаров с детальными характеристиками |
| `warranty-policy.md` | 103 | Политика гарантии, пакеты TechCare, процедуры возврата |
| `shipping-delivery.md` | 152 | Способы доставки, оплаты, Trade-In программа |
| `faq-technical-support.md` | 260 | FAQ по технической поддержке всех категорий товаров |

### Табличные данные (CSV)

| Файл | Записей | Описание |
|------|---------|----------|
| `sales-2024-q1.csv` | 170 | Заказы за Q1 2024 (январь-март) |
| `customer-reviews.csv` | 120 | Отзывы клиентов с оценками 3-5 звезд |
| `inventory-stock.csv` | 30 | Остатки товаров на 2 складах |

**Общий объем:** ~1600 строк данных

## 🔗 Взаимосвязи данных

Все файлы связаны через:
- **SKU товаров** - единые артикулы во всех документах
- **Customer ID** - идентификаторы клиентов в заказах и отзывах
- **Категории** - товары группируются по категориям
- **Даты** - хронологическая связь между заказами и отзывами

### Схема связей

```
product-catalog.md (SKU) 
    ↓
    ├→ sales-2024-q1.csv (заказы с SKU)
    ├→ inventory-stock.csv (остатки по SKU)
    └→ customer-reviews.csv (отзывы на SKU)
        ↑
sales-2024-q1.csv (customer_id) → customer-reviews.csv
```

## 🎯 Примеры использования

### Простые запросы (RAG)
```
Q: Какая гарантия на смартфоны?
A: Стандартная гарантия 12 месяцев, расширенная до 36 месяцев с TechCare

Q: Сколько стоит iPhone 15 Pro Max?
A: 119 990 руб. за версию 256GB

Q: Какие способы доставки доступны?
A: Курьер, самовывоз, СДЭК, PickPoint, Boxberry
```

### SQL запросы (табличные данные)
```
Q: Какая общая сумма продаж за январь 2024?
A: SELECT SUM(total_price) FROM sales WHERE date LIKE '2024-01%'

Q: Какой товар имеет больше всего отзывов?
A: SELECT product_name, COUNT(*) FROM reviews GROUP BY product_sku

Q: Какие товары заканчиваются на складе?
A: SELECT * FROM inventory WHERE available_quantity < reorder_level
```

### Кросс-документные запросы
```
Q: Покажи характеристики и отзывы на Sony WH-1000XM5
→ Нужны: product-catalog.md + customer-reviews.csv

Q: Клиент купил Samsung Galaxy S24 Ultra, не заряжается. Что делать?
→ Нужны: sales-2024-q1.csv + faq-technical-support.md + warranty-policy.md

Q: Какие товары с оценкой 5 звезд есть на складе в Москве?
→ Нужны: customer-reviews.csv + inventory-stock.csv + product-catalog.md
```

## 🚀 Быстрый старт

### 1. Клонирование репозитория
```bash
git clone https://github.com/yourusername/techvista-rag-demo.git
cd techvista-rag-demo
```

### 2. Использование с n8n RAG Workflow

1. Загрузите все файлы в Google Drive
2. Импортируйте n8n workflow для RAG
3. Подключите к векторной БД (Pinecone, Supabase, PostgreSQL с PGVector)
4. Запустите индексацию документов
5. Начните задавать вопросы!

### 3. Использование с LangChain

```python
from langchain.document_loaders import DirectoryLoader
from langchain.vectorstores import Pinecone
from langchain.embeddings import OpenAIEmbeddings

# Загрузка документов
loader = DirectoryLoader('./techvista-rag-demo', glob="**/*.md")
docs = loader.load()

# Создание векторного хранилища
embeddings = OpenAIEmbeddings()
vectorstore = Pinecone.from_documents(docs, embeddings)

# Поиск
query = "Какая гарантия на ноутбуки?"
results = vectorstore.similarity_search(query)
```

## 📊 Статистика

- **15 товаров** в каталоге (смартфоны, ноутбуки, аудио, умный дом)
- **170 заказов** за Q1 2024
- **120 отзывов** клиентов
- **10 городов** доставки
- **2 склада** (Москва, Санкт-Петербург)
- **5 способов** оплаты
- **5 способов** доставки

## 🛠 Технические детали

- **Кодировка:** UTF-8
- **Формат дат:** YYYY-MM-DD
- **Формат CSV:** RFC 4180
- **Markdown:** CommonMark спецификация
- **Язык:** Русский

## 📝 Лицензия

MIT License - см. [LICENSE](LICENSE) для деталей.

## 🤝 Участие в проекте

Приветствуются Pull Requests! См. [CONTRIBUTING.md](CONTRIBUTING.md) для деталей.

### Что можно улучшить:
- Добавить больше товаров
- Расширить FAQ
- Добавить данные за другие кварталы
- Создать более сложные сценарии запросов
- Добавить примеры на других языках программирования

## 📞 Контакты

**Автор:** CodeGeek  
**Репозиторий:** https://github.com/yourusername/techvista-rag-demo  
**Issues:** https://github.com/yourusername/techvista-rag-demo/issues

## ⭐ Если проект полезен

Поставьте звезду на GitHub! Это помогает другим найти проект.

---

**Версия:** 1.0.0  
**Дата:** 2024-03-30  
**Статус:** Стабильный релиз
