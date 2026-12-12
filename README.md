# Gor Badalyan — Design & Print

Готовый статический сайт для GitHub Pages.

1. Создайте публичный репозиторий (например, `gor-portfolio`).
2. Загрузите **содержимое** архива в корень репозитория, включая `.nojekyll` и каталог `assets`.
3. Settings → Pages → Build and deployment → Source: Deploy from a branch.
4. Branch: `main`, folder: `/(root)` → Save.
5. После успешной публикации откройте адрес в Settings → Pages.

Для локальной проверки откройте `index.html` или запустите `python -m http.server 8000`.

- `index.html` — разметка сайта и исходное русское содержимое.
- `styles.css` — внешний вид.
- `app.js` — тексты RU/HY/EN, фильтры, карточки и переключение языка.
- `hero.js` — Magnetic Grid.
- `assets/` — WebP, PDF и favicon.

Не требуется Node.js, сборка, серверная часть или внешние библиотеки. Пути относительные. URL сайта пока неизвестен, поэтому canonical и sitemap с абсолютными адресами не добавлены. Портфолио содержит концептуальные проекты.
