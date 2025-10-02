# eurostat

# Steel Market Early Warning PoC

## Описание (RU)
Это прототип системы раннего предупреждения для рынка стали.  
Система автоматически:
- Загружает ключевые макроэкономические индикаторы (Eurostat: Industrial Production, Construction Production, Automotive).  
- Обрабатывает данные (очистка, индексы, лаги, сезонность).  
- Строит эконометрическую модель (VAR + ARIMA) для прогноза на 3–6 месяцев.  
- Собирает новости (RSS) и рассчитывает индекс тональности (sentiment).  
- Объединяет прогноз и новости → генерирует сигнал ("UP", "DOWN", "NEUTRAL").  
- Формирует автоматический отчёт (HTML) и интерактивный дашборд (Shiny).

**Цель PoC** — показать, как можно сократить лаг официальной статистики, дополнив её индикаторами новостей, и заранее выявлять риски или возможности.

---

## Description (EN)
This is a **Proof-of-Concept** early warning system for the steel market.  
It automatically:
- Fetches key macro indicators from Eurostat (Industrial Production, Construction Production, Automotive).  
- Cleans and prepares time-series features (lags, moving averages, seasonality).  
- Builds econometric forecasts (VAR + ARIMA) for 3–6 months ahead.  
- Collects news (RSS feeds) and computes sentiment index.  
- Combines forecasts with sentiment into a simple rule-based signal ("UP", "DOWN", "NEUTRAL").  
- Generates automated reports (HTML) and an interactive Shiny dashboard.

**Goal of this PoC** — demonstrate how to complement official statistics with real-time signals and provide actionable early warnings.

---

## Как запустить (RU)
1. Установить R (версия 4.3+) и RStudio.  
2. Склонировать репозиторий:  
   ```bash
   git clone https://github.com/YOURNAME/steel-poc.git
   cd steel-poc
