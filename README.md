<div align="center">

![Inexorable0x0 — LLM tooling · desktop apps · networking](assets/banner.svg)

[![Telegram](https://img.shields.io/badge/Telegram-%40Inexorable__0x0-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Inexorable_0x0)

</div>

---

## 👋 О себе / About me

**RU.** Инженер-разработчик. Создаю инструменты для работы с большими языковыми моделями, настольные приложения и сетевые утилиты. Ценю автоматизацию, низкоуровневую работу и быстрые решения без лишних зависимостей.

**EN.** Software engineer. I build tools for working with large language models, desktop applications, and networking utilities. I value automation, low-level work, and fast solutions without unnecessary dependencies.

---

## ⚡ ZeusLLM — авторский CUDA-движок инференса

<div align="center">
  <a href="https://github.com/Inex0rablePwz/zeusllm">
    <img src="assets/zeusllm-card.svg" alt="ZeusLLM — Qwen4-35B-A3B CUDA inference engine" width="100%">
  </a>
</div>

**RU.** Авторский движок инференса Qwen4-35B-A3B на одной RTX 3090 24 ГБ (CUDA sm_86, C++20): полный контекст **1 048 576 токенов** через q8 KV и KV streaming, спекулятивный декод **DFlash2 (~300 tok/s)**, собственные GGUF-ридер, BPE-токенизатор и CUDA-ядра. Архитектура, замеры и протокол тестов — в репозитории.

**EN.** Author-built CUDA inference engine for Qwen4-35B-A3B on a single RTX 3090 24 GB (sm_86, C++20): full **1M context** via q8 KV streaming, **DFlash2 speculative decoding (~300 tok/s)**, custom GGUF reader, BPE tokenizer and CUDA kernels.

<p align="center">
  <a href="https://github.com/Inex0rablePwz/zeusllm"><img src="https://img.shields.io/badge/Repository-zeusllm-38bdf8?style=for-the-badge&logo=github&logoColor=white" alt="Repository"></a>
  <a href="https://github.com/Inex0rablePwz/zeusllm/blob/master/docs/ARCHITECTURE.md"><img src="https://img.shields.io/badge/Architecture-docs-8b5cf6?style=for-the-badge" alt="Architecture"></a>
  <a href="https://github.com/Inex0rablePwz/zeusllm/blob/master/docs/BENCHMARKS.md"><img src="https://img.shields.io/badge/Benchmarks-docs-22c55e?style=for-the-badge" alt="Benchmarks"></a>
  <a href="https://github.com/Inex0rablePwz/zeusllm/blob/master/docs/TESTS.md"><img src="https://img.shields.io/badge/Tests-docs-f59e0b?style=for-the-badge" alt="Tests"></a>
</p>

---

## 🛠 Технологический стек / Tech stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)

---

## 🚀 Проекты / Projects

**AI & Search**
- [**ai-search**](https://github.com/Inex0rablePwz/ai-search) — поисковый API и MCP-сервер на Go: SearXNG, RSS-новости, ранжирование релевантности, MCP. *(Go)*
- [**mcp-doc-reader**](https://github.com/Inex0rablePwz/mcp-doc-reader) — MCP-сервер для чтения документов PDF / DOCX / XLSX / CSV / HTML. *(Go)*
- [**searxng**](https://github.com/Inex0rablePwz/searxng) — конфигурация развёртывания SearXNG для AI-поиска. *(Docker)*
- [**kiwix-api**](https://github.com/Inex0rablePwz/kiwix-api) — API для офлайн-энциклопедий Kiwix. *(Python)*
- [**web-fetch**](https://github.com/Inex0rablePwz/web-fetch) — сервис загрузки и извлечения веб-страниц. *(Python)*
- [**web-scraper**](https://github.com/Inex0rablePwz/web-scraper) — веб-скрапер. *(Node.js)*

**Infrastructure & Tools**
- [**inexorable-lab**](https://github.com/Inex0rablePwz/inexorable-lab) — панель мониторинга и управления домашней инфраструктурой: серверы, Docker, сервисы, метрики, уведомления. *(Python / FastAPI)*
- [**baidi240-lcd-linux**](https://github.com/Inex0rablePwz/baidi240-lcd-linux) — Linux-демон для LCD-экрана СЖО: живая температура CPU, USB-HID, systemd. *(Python)*

**AI Runtime**
- [**zeusllm**](https://github.com/Inex0rablePwz/zeusllm) — авторский CUDA-движок инференса Qwen4-35B-A3B (sm_86): контекст 1M (q8 KV streaming), DFlash2 спекулятивный декод (~300 tok/s), собственные GGUF-ридер, BPE-токенизатор и CUDA-ядра. *(C++20 / CUDA)*

---

## 🎯 Направления / Focus areas

| Область / Area | Что делаю / What I do |
|---|---|
| **AI & LLM** | инструменты для работы с языковыми моделями, локальный запуск, ИИ-агенты |
| **Desktop** | Electron / React приложения, нативные интеграции |
| **Networking** | VPN-шлюзы, прокси, сетевые утилиты |
| **Linux & Systems** | демоны, hardware-мониторинг, systemd, USB HID |

---

## 📊 Статистика / Stats

<div align="center">

![Streak stats](https://github-readme-streak-stats.herokuapp.com/?user=Inex0rablePwz&hide_border=true)

</div>

---

<div align="center">

### 📫 Связаться / Contact

[![Telegram](https://img.shields.io/badge/Telegram-%40Inexorable__0x0-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Inexorable_0x0)

</div>
