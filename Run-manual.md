**Для запуска проекта Megazord на вашем компьютере, выполните следующие шаги:**

# 1. Получение токена для доступа к пакетам GitHub
 Перейдите по ссылке [создания нового токена](https://github.com/settings/tokens/new) и выберите права read:packages.

# 2. Авторизация в Docker с использованием токена
Откройте терминал и выполните команду:
`docker login ghcr.io -u yourgithubusername`

Введите полученный токен.

# 3. Клонирование репозитория
Склонируйте репозиторий проекта Megazord:
`git clone https://github.com/open-cu/megazord-backend`

# 4. Переход в директорию с проектом
Перейдите в директорию с проектом:
`cd megazord-backend`

# 5. Запуск Docker Compose
Запустите Docker Compose для развертывания всех необходимых сервисов:
`docker-compose --env-file .env up --build`

# 6. Открытие проекта в браузере
Откройте браузер и перейдите по адресу:
`http://localhost:3000`

***
Эти шаги должны запустить проект Megazord. Убедитесь, что у вас установлены Docker и Docker Compose на вашем компьютере.