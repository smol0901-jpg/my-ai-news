# Meta выпустила Muse Glimmer 1.5 — 30B открытую модель для локальных coding-агентов

Meta представила Muse Glimmer 1.5 — обновлённую 30-миллиардную open-weights модель, созданную специально для coding и agentic задач. Она доступна на Ollama, работает локально на одном GPU или Mac и поддерживает изображения плюс контекст до 1 млн токенов.

## Что произошло
19–20 декабря 2026 года Meta (через Meta Superintelligence Labs) выпустила Muse Glimmer 1.5. Модель полностью переобучена на эффективной архитектуре предыдущей версии, лицензия Apache 2.0.

Ключевые особенности:
- 30B параметров (dense)
- Работает на одном 24 GB GPU (RTX 4090 и аналоги) или 32 GB Mac (4-bit)
- Контекст до 1 048 576 токенов
- Поддержка text + image input (скриншоты, документы, графики)
- Tool calling и reasoning levels (low/medium/high/xhigh)
- Доступна в Ollama: `ollama run muse-glimmer-1.5`

Бенчмарки (по данным релиза): сильный рост на DeepSWE, Terminal-Bench и AutomationBench по сравнению с 1.0.

## Почему это важно
Локальные агенты становятся реальностью. Вместо облачных API можно запускать серьёзный coding-агент на своей машине — приватность, нулевая стоимость инференса после скачивания, работа offline.

Для разработчиков и команд это снижает зависимость от провайдеров и открывает путь к полностью локальным workflow (Claude Code / OpenCode-подобные инструменты через Ollama).

## Ключевые моменты
- 30B open-weights, Apache 2.0
- 1M контекст + image input
- Запуск на одном consumer GPU / Mac
- Уже в Ollama
- Сильный прирост в agentic coding бенчмарках

—
Александр · asv_prod
ВК: https://vk.com/smolyAninovchef
Дзен: https://dzen.ru/asv_prod
Telegram: https://t.me/asv_prod
