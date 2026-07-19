<h1 align="center">RoVPN</h1>
<h3 align="center">Коммерческий подписочный SaaS-сервис (Telegram Mini App)</h3>

<p align="center">
  <i>Действующий подписочный SaaS на Go: сотни активных пользователей, работающая монетизация,<br>продакшн-инфраструктура на распределённой сети серверов.</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" />
  <img src="https://img.shields.io/badge/Telegram_Mini_App-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/статус-в_продакшене-success?style=flat-square" />
  <img src="https://img.shields.io/badge/версия_приложения-2.1.4-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/код-закрытый_(коммерческий)-lightgrey?style=flat-square" />
</p>

> 📕 **Это витрина проекта.** Исходный код закрыт — RoVPN коммерческий продукт.
> Здесь собраны скриншоты, архитектура и технологический стек, чтобы показать масштаб и инженерные решения.

---

## 💡 О проекте

**RoVPN** — подписочный SaaS-сервис, полностью реализованный внутри **Telegram** в формате Mini App(@approvpn_bot).
Пользователь запускает мини-приложение прямо в мессенджере, пополняет баланс, подключает устройства
и получает конфигурацию для любой платформы — без отдельного сайта и регистраций.

Проект пройден **полным циклом одним разработчиком**: архитектура → бэкенд → инфраструктура →
биллинг → эксплуатация → поддержка пользователей.

---

## 📱 Скриншоты

<table>
  <tr>
    <td align="center"><img src="docs/01-dashboard.jpg" width="230"/><br><sub><b>Главный экран</b><br>баланс и устройства</sub></td>
    <td align="center"><img src="docs/02-balance-referral.jpg" width="230"/><br><sub><b>Тарифы и рефералка</b><br>биллинг и бонусы</sub></td>
    <td align="center"><img src="docs/03-select-device.jpg" width="230"/><br><sub><b>Выбор устройства</b><br>6 платформ</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/04-connect.jpg" width="230"/><br><sub><b>Подключение</b><br>импорт конфигурации</sub></td>
    <td align="center"><img src="docs/05-themes.jpg" width="230"/><br><sub><b>Темы оформления</b><br>космос и планеты</sub></td>
    <td align="center"><img src="docs/06-language.jpg" width="230"/><br><sub><b>Локализация</b><br>RU / EN / 中文</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/07-devices.jpg" width="230"/><br><sub><b>Управление устройствами</b> — переименование и отвязка</sub></p>

---

## ✨ Возможности

- 💳 **Подписочная модель** — посуточное списание с баланса, тариф за каждое устройство
- 🧾 **Онлайн-оплата** — приём платежей через платёжного провайдера (СБП, карты, крипта)
- 📲 **Мультиплатформенное подключение** — iOS, Android, macOS, Windows, Android TV, Apple TV
- 🔗 **Импорт конфигурации** — в один тап, по QR-коду или ссылке
- 👥 **Реферальная программа** — бонусы на баланс за приглашённых друзей
- 🖥️ **Управление устройствами** — добавление, переименование, отвязка
- 🌍 **Локализация** — русский, английский, китайский
- 🎨 **Кастомные темы** оформления
- 💬 **Чат поддержки** и раздел «О приложении» с юридическими документами
- 🛠️ **Операторская админ-панель** для управления пользователями и нодами

---

## 🧩 Технологический стек

| Слой | Технологии |
|---|---|
| **Backend** | Go, chi (router), pgx |
| **Клиент** | Telegram Mini App (HTML/CSS/JS) + Telegram Bot API |
| **Данные** | PostgreSQL, Redis |
| **Платежи** | интеграция с платёжным провайдером (СБП / карты / крипто), обработка вебхуков |
| **VPN-ядро** | Remnawave (Xray-core, VLESS) + кастомный балансировщик на Go |
| **Инфраструктура** | Docker, Docker Compose, Nginx |
| **Мониторинг** | Prometheus + node_exporter, Loki + Promtail, Grafana (алерты в Telegram) |

---

## 🏗️ Архитектура (высокоуровнево)

```
        ┌──────────────────────────┐
        │   Telegram Mini App      │   клиент внутри Telegram
        └───────────┬──────────────┘
                    │ REST API (авторизация через Telegram WebApp initData)
        ┌───────────▼──────────────┐
        │   Go Backend (chi)       │   бизнес-логика, биллинг, вебхуки
        │  ├─ PostgreSQL           │   пользователи, подписки, платежи, ноды
        │  ├─ Redis                │   кэш / состояние
        │  ├─ Платёжный провайдер  │   создание платежей + обработка вебхуков
        │  └─ Remnawave API        │   управление VPN-подписками
        └───────────┬──────────────┘
                    │
        ┌───────────▼──────────────┐
        │  Балансировщик (Go)      │   выбор оптимального узла на устройство
        └───────────┬──────────────┘
                    │
        ┌───────────▼──────────────┐
        │  Распределённая сеть VPN-нод   │  вход → выход, балансировка нагрузки
        └──────────────────────────┘
```

**Инженерные решения:**
- ⚖️ **Балансировка нагрузки** по нодам с лимитом пользователей на узел и авто-переключением
- 🔁 **Автоматический failover** — отказоустойчивая распределённая сеть узлов
- 🔄 **Автосинхронизация нод** из панели по расписанию (онлайн/офлайн-статусы)
- 📊 **Полный мониторинг** метрик и логов с алертами в Telegram
- 🧱 **Чистое разделение слоёв**: config · db · models · api · bot · middleware · платежи

---

## 👤 Роль в проекте

Основатель и **backend-разработчик**. Самостоятельно:

- спроектировал архитектуру и написал бэкенд на Go (REST API, вебхуки, фоновые задачи);
- реализовал биллинг, реферальную систему и интеграцию с платёжным провайдером;
- построил и эксплуатирую продакшн-инфраструктуру (Docker, PostgreSQL, Redis, Nginx) на распределённой сети серверов;
- настроил мониторинг (Prometheus / Loki / Grafana) с алертингом;
- веду поддержку пользователей и обработку платежей.

---

<p align="center">
  <sub>Автор: <a href="https://github.com/GoCoreDevelopment">GoCoreDevelopment</a> · продукт: <b>rovpn.io</b></sub>
</p>
