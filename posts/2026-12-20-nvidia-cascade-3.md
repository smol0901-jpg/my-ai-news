# NVIDIA выпустила Nemotron-Labs Cascade-3 — 30B MoE для агентного кодинга

NVIDIA открыла веса модели Cascade-3: 30 миллиардов параметров с активацией всего ~3B, заточенную под автономные coding-агенты. На Terminal Bench 2.1 она почти догнала Qwen4.

## Что произошло
18 декабря 2026 года NVIDIA опубликовала на Hugging Face Nemotron-Labs Cascade-3-30B-A3B. Это открытая Mixture-of-Experts модель (лицензия OpenMDW 1.1) с гибридной архитектурой: 23 слоя Mamba, 23 MoE и 6 attention.

Ключевые характеристики:
- ~31.6B общих параметров, ~3B активных на токен
- Контекст до 1 млн токенов
- Обучена на почти 1 млн сред и задач (software engineering, terminal, cybersecurity, 3D)
- Использованы Cascade RL и multi-domain on-policy distillation
- Поддерживает thinking и instruct режимы, совместима с mini-swe-agent, Claude Code, OpenCode, OpenHands

На бенчмарках NVIDIA: 85.3 на Terminal Bench 2.1 (почти как Qwen4 35B-A3B), 75.7 на SWE Verified, 74.5 на CyberGym.

## Почему это важно
Открытые агентные модели, которые реально сильные в терминале и SWE, продолжают догонять закрытые решения. С активацией только 10% параметров Cascade-3 даёт возможность запускать coding-агентов локально или на одном GPU, сохраняя контроль над данными.

В контексте ограничений Anthropic на исследования претрейна и локального Muse Glimmer от Meta видно, что индустрия одновременно открывает инструменты и ставит предохранители. Для разработчиков это ещё один сильный open-weights вариант для self-hosted агентов.

## Ключевые моменты
- 30B total / ~3B active, OpenMDW 1.1
- Гибрид Mamba + MoE + attention, 1M контекст
- Сильные результаты на Terminal Bench и SWE
- Обучена на ~1 млн агентных сред
- Доступна на Hugging Face, поддержка популярных harnesses

—
Александр · asv_prod
ВК: https://vk.com/smolyAninovchef
Дзен: https://dzen.ru/asv_prod
Telegram: https://t.me/asv_prod
