# Инструкция по деплою сайта

## Вариант 1: Vercel (Рекомендуется) ⚡

### Шаги:
1. Запустите команду для авторизации:
   ```bash
   vercel login
   ```
   Откроется браузер для входа через GitHub/Email

2. После авторизации запустите:
   ```bash
   vercel --yes
   ```

3. Сайт будет доступен по адресу вида: `https://your-project-name.vercel.app`

---

## Вариант 2: Netlify Drop (Самый простой) 🎯

1. Откройте https://app.netlify.com/drop
2. Перетащите папку `FIG` в браузер
3. Сайт будет доступен сразу по адресу вида: `https://random-name.netlify.app`

---

## Вариант 3: GitHub Pages

1. Создайте репозиторий на GitHub
2. Загрузите код:
   ```bash
   git remote add origin YOUR_GITHUB_REPO_URL
   git push -u origin main
   ```
3. В настройках репозитория включите GitHub Pages
4. Сайт будет доступен по адресу: `https://YOUR_USERNAME.github.io/FIG`

---

## Вариант 4: Cloudflare Pages

1. Зарегистрируйтесь на https://pages.cloudflare.com
2. Подключите GitHub репозиторий или загрузите файлы
3. Сайт будет доступен по адресу вида: `https://your-project.pages.dev`



