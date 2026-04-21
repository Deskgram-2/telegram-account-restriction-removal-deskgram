# Снятие ограничений Telegram-аккаунтов в Deskgram 2

Снятие ограничений в Deskgram 2 помогает работать с Telegram-аккаунтами, которые столкнулись с банами, заморозками и другими ограничениями. Этот модуль полезен, когда нужно не просто запустить новый сценарий, а сначала восстановить рабочее состояние аккаунтов через recovery-настройки, антикапчу и безопасный процесс обработки.

[Главный хаб Deskgram 2](https://github.com/Deskgram-2/deskgram-2-telegram-automation) · [Сайт](https://deskgram2.com/) · [Telegram-бот](https://t.me/DG2welcomebot) · [Web preview](https://deskgram2.com/web-preview?path=%2Fapp-demo%2F&lang=ru)

## Интерактивный Web Preview

[![Interactive Demo](https://img.shields.io/badge/DEMO-Try_in_Browser-brightgreen?style=for-the-badge&logo=google-chrome)](https://deskgram2.com/web-preview?path=%2Fapp-demo%2Ffunctions%2Fremoving_restrictions&lang=ru)

Попробовать модуль в браузере: [Открыть веб-превью](https://deskgram2.com/web-preview?path=%2Fapp-demo%2Ffunctions%2Fremoving_restrictions&lang=ru)

Через веб-превью удобно заранее посмотреть режимы восстановления, anti-captcha и структуру настроек без установки.

## Скриншоты

![Основной экран](assets/screenshots/restrictions-removal__main__ru.png)

![Выбор режима](assets/screenshots/restrictions-removal__mode-select__ru.png)

![Anti-captcha и playwright](assets/screenshots/restrictions-removal__anti-captcha__ru.png)

![Выбор аккаунтов](assets/screenshots/restrictions-removal__accounts__ru.png)

## Кратко о модуле

| Параметр | Что внутри |
|---|---|
| Основная задача | Восстановление Telegram-аккаунтов после ограничений |
| Важные блоки | Режимы recovery, freeze-параметры, anti-captcha, playwright, логи |
| Полезен для | Recovery-процессов, восстановления доступа, подготовки к повторной работе |
| Связанные модули | Авторизация аккаунтов, Панель аккаунтов, Прокси, Настройки |

## Что умеет модуль

- работать с разными режимами восстановления;
- использовать антикапчу и связанные recovery-настройки;
- показывать статистику, логи и состояние обработки;
- подключать playwright-слой для сложных сценариев;
- помогать вернуть аккаунты в рабочий контур.

## Быстрый старт

1. Определите, какой тип ограничения нужно снимать.
2. Выберите подходящий режим восстановления.
3. Настройте anti-captcha, playwright и служебные параметры.
4. Выберите аккаунты и запустите recovery-процесс.
5. После восстановления проверьте аккаунты и переведите их в следующий модуль.

## С чем лучше сочетать

- [Авторизация Telegram-аккаунтов](https://github.com/Deskgram-2/telegram-account-authentication-deskgram), если до восстановления или после него нужно заново пройти auth-процесс.
- [Панель аккаунтов](https://github.com/Deskgram-2/telegram-account-manager-deskgram), если нужно собрать выборку проблемных аккаунтов.
- [Прокси](https://github.com/Deskgram-2/telegram-proxy-manager-deskgram), если recovery-сценарий завязан на рабочую сетевую инфраструктуру.
- [Настройки](https://github.com/Deskgram-2/telegram-automation-settings-deskgram), если важно выровнять системные параметры перед восстановлением.

## Когда особенно полезен

- когда аккаунты уперлись в ограничения и не готовы к обычной работе;
- когда нужен recovery-слой перед повторным запуском модулей;
- когда требуется более сложный технический процесс, чем просто повторный вход;
- когда важно централизованно вести восстановление, а не разбирать каждый аккаунт вручную.

## Сценарии применения

### Сценарий 1. Возврат проблемной сетки в рабочий строй

Если часть аккаунтов выпала из процесса из-за ограничений, модуль помогает собрать их в отдельный recovery-pass и не смешивать с остальной инфраструктурой.

### Сценарий 2. Recovery перед новой волной задач

Перед рассылкой, подписками или другими сценариями восстановления можно провести техпроход, чтобы не тянуть в работу проблемные аккаунты.

### Сценарий 3. Сложный антибановый контур

Когда одного повторного логина недостаточно, а нужен anti-captcha и дополнительная настройка поведения, этот модуль дает более технический recovery-интерфейс.

## Что выбрать: авторизацию аккаунтов или снятие ограничений

| Если задача такая | Лучше использовать |
|---|---|
| Нужно просто авторизовать новый или разлогиненный аккаунт | [Авторизация аккаунтов](https://github.com/Deskgram-2/telegram-account-authentication-deskgram) |
| Аккаунт уже сталкивается с ограничениями и нужен recovery | [Снятие ограничений](https://github.com/Deskgram-2/telegram-account-restriction-removal-deskgram) |
| Нужен маршрут `зайти -> проверить -> восстановить` | Сначала авторизация, затем recovery при необходимости |
| Нужна антикапча и дополнительная техническая настройка | Снятие ограничений |

## Смежные репозитории

- [Главный хаб Deskgram 2](https://github.com/Deskgram-2/deskgram-2-telegram-automation)
- [Авторизация Telegram-аккаунтов](https://github.com/Deskgram-2/telegram-account-authentication-deskgram)
- [Панель аккаунтов](https://github.com/Deskgram-2/telegram-account-manager-deskgram)
- [Прокси](https://github.com/Deskgram-2/telegram-proxy-manager-deskgram)
- [Настройки](https://github.com/Deskgram-2/telegram-automation-settings-deskgram)
- [Прогрев аккаунтов](https://github.com/Deskgram-2/telegram-account-warmup-deskgram)

## FAQ

### Можно ли открыть модуль в браузере до установки?

Да. Веб-превью позволяет заранее посмотреть recovery-интерфейс, вкладки настроек и понять, нужен ли вам именно этот технический сценарий.

### Этот модуль нужен для новых аккаунтов?

Обычно нет. Для новых или просто разлогиненных аккаунтов чаще нужен модуль авторизации. Этот раздел полезен тогда, когда аккаунты уже столкнулись с ограничениями.

### Когда recovery логичнее делать отдельно от основной рабочей сетки?

Почти всегда. Лучше сначала собрать проблемные аккаунты в отдельный проход через [панель аккаунтов](https://github.com/Deskgram-2/telegram-account-manager-deskgram), восстановить их, а уже потом возвращать в общую инфраструктуру.
