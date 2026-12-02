# Сайт продюсерского центра MyTeam

Живой сайт: https://myteamcompany.pages.dev

## Деплой
- Cloudflare Pages (проект `myteamcompany`) подключён к этому репо: каждый push в `main` сам выкладывается на сайт за ~1 минуту. Ни Chrome, ни zip, ни токенов не нужно.
- Перед правкой: `git pull --rebase` (в репо могут коммитить другие сессии).
- Коммит: `git -c user.name="sinfl0wr" -c user.email="sinfl0wr@users.noreply.github.com" commit ...` (с личной почтой коммит блокируется).
- После push проверить: `curl -s https://myteamcompany.pages.dev/?v=$RANDOM | grep "<новая строка>"`.

## Код и проверка
- Один `index.html` + `vendor/` (GSAP, ScrollTrigger, Lenis) + `assets/`.
- Бренд и правила сайта — в документе проекта claude/myteam-company-brand.md.
- Мобилку проверять у себя: playwright + /usr/bin/google-chrome, эмуляция iPhone 13, локальный http.server. Егор смотрит в Chrome на айфоне и на маке; поведение панелей Safari/Chrome iOS видно только на настоящем айфоне.

## Обязательно перед правками
- Прочитать документ проекта claude/mobile-sites-playbook.md — правила плавности на телефоне, особенности айфона и правки Егора по вёрстке. Новые находки дописывать туда же.
