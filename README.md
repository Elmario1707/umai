# UMAI Logistics

Сайт лежит в папке docs. Резервные копии и data.json в этот репозиторий не загружать.

## Перед переездом
Данные хранятся в браузере и привязаны к адресу сайта. На новом адресе будет пусто.
Сначала на старом адресе скачай копию «Раскладки» (Настройки) и копию ФБС, потом восстанови их на новом.

## GitHub Pages
1. Создай репозиторий (на бесплатном тарифе для Pages он должен быть публичным).
2. Загрузи всё содержимое этой папки (Add file → Upload files, перетащить).
3. Settings → Pages → Deploy from a branch → main, папка /docs → Save.

## Firebase Hosting (нужен компьютер с Node.js)
Создай проект на console.firebase.google.com, затем в этой папке:

    npm install -g firebase-tools
    firebase login
    firebase use --add
    firebase deploy --only hosting
