# Бот «Гриффин номера» (бесплатный вариант: Render Web Service + UptimeRobot + Upstash)

1. Upstash: создайте бесплатную Redis-базу, скопируйте UPSTASH_REDIS_REST_URL и UPSTASH_REDIS_REST_TOKEN
   (вкладка REST API). Карту не привязывайте.
2. GitHub: загрузите ad_bot.py, requirements.txt, render.yaml в приватный репозиторий.
3. Render: New -> Blueprint, выберите репозиторий, введите переменные
   AD_BOT_TOKEN, ADMIN_ID, DEEPSEEK_API_KEY, UPSTASH_REDIS_REST_URL, UPSTASH_REDIS_REST_TOKEN.
4. В логах: «мини-сервер запущен» и «бот запущен (состояние в Upstash)».
5. UptimeRobot: Add New Monitor -> HTTP(s), URL вашего сервиса на Render
   (вида https://griffin-ad-bot.onrender.com), интервал 5 минут. Это не даёт сервису уснуть.

Токены в репозиторий не кладите.
