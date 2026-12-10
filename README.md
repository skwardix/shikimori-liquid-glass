# Shikimori — Liquid Glass

Светлая пользовательская CSS-тема Shikimori: голубые стеклянные поверхности, лавандовые акценты манги, оформление профиля, списков и карточек произведений.

## Установка

Сохраните копию текущего CSS. В настройках Shikimori откройте «Внешний вид сайта», замените содержимое поля CSS этим блоком и сохраните:

```css
@import url(https://css-club.web.app/css/fixed_cover.min.css);
@import url(https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.2.0/css/all.min.css);
@import url(https://css-club.web.app/css/rate_module.min.css);
@import url(https://css-club.web.app/css/favorites_grid.min.css);
@import url(https://css-club.web.app/css/u-carousel.css);
@import url(https://css-club.web.app/css/custom_tabs.css);
@import url(https://css-club.web.app/css/custom_posters.min.css);
@import url(https://css-club.web.app/css/CodeMirror_dark.css);
@import url(https://css-club.web.app/css/profile-content-layout-v1.css);
@import url(https://shiki-theme.web.app/test/use-tabs.css);
@import url("https://raw.githubusercontent.com/ed-main/ed-main.github.io/master/cssfiles/q03_history_bookmarks.css");
@import url(https://css-club.web.app/css/profile-achievements-layout-v1.css);

@import url("https://raw.githubusercontent.com/skwardix/shikimori-liquid-glass/main/shikimori-liquid-glass.css");
```

Тот же блок находится в [install.css](install.css). Важно подключить весь блок: Shikimori не разворачивает вложенные импорты этой темы, поэтому 12 внешних модулей перечислены явно перед основной темой.

## Обновление

Редактируйте `shikimori-liquid-glass.css` в ветке `main`. После изменения сбросьте кеш по адресу https://shikimori.io/tests/reset_styles_cache, указав URL:

https://raw.githubusercontent.com/skwardix/shikimori-liquid-glass/main/shikimori-liquid-glass.css

Внешние модули остаются зависимостями темы; их доступность управляется их авторами. Оптические эффекты — CSS-имитация Liquid Glass. Полная мобильная поддержка не заявляется.
