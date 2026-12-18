# Бот «Гриффин номера»

## Upstash (чтобы баны и настройки не пропадали)
1. upstash.com -> Create Database (Redis), тариф Free. Банковскую карту не привязывайте.
2. На странице базы, вкладка REST API: скопируйте UPSTASH_REDIS_REST_URL и UPSTASH_REDIS_REST_TOKEN.

## Деплой
1. Загрузите все файлы из этой папки в приватный репозиторий на GitHub.
2. render.com: New -> Blueprint, выберите репозиторий (подхватится render.yaml).
3. Введите переменные: AD_BOT_TOKEN, ADMIN_ID, DEEPSEEK_API_KEY,
   UPSTASH_REDIS_REST_URL, UPSTASH_REDIS_REST_TOKEN.
4. В логах должно появиться «бот запущен (состояние в Upstash)». Напишите боту /start.

Токены в репозиторий не кладите. Без переменных Upstash бот хранит состояние в файле.
