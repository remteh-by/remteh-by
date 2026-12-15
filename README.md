# RemTeh · приложения и инструменты

Развиваем приложения для Remote Play и наблюдаемой диагностики устройств. Репозиторий, пакет и проверка на конкретном устройстве — разные этапы: ниже указаны фактические платформы и публичные каналы.

[♡ Поддержать RemTeh на Ko-fi](https://ko-fi.com/pavelzayats) · Все тесты доступны бесплатно.

## Быстрые тесты онлайн

[**Мышь: кнопки и удержание →**](https://remteh-by.github.io/Mouse-Tester/#buttons) · [**Колесо →**](https://remteh-by.github.io/Mouse-Tester/#wheel) · [**Движение →**](https://remteh-by.github.io/Mouse-Tester/#movement) · [**Рисование →**](https://remteh-by.github.io/Mouse-Tester/#sensor) · [**Отчёт →**](https://remteh-by.github.io/Mouse-Tester/#report)

[**Геймпад: открыть вебдиагностику RemTeh →**](https://remteh.by/remont-gamepadov/diagnostika-gejmpada)

[**Device Lab: открыть историю и сравнение отчётов →**](https://remteh-by.github.io/Device-Lab/) · [**Тест мыши на RemTeh.by →**](https://remteh.by/remont-myshek/test-myshek)

| Проект | Назначение и платформа | Загрузка / исходники | Статус |
|---|---|---|---|
| **Deckivo** | PS5 Remote Play; Android ARM64, macOS Apple Silicon, подготовленная Switchroot Ubuntu ARM64 | [Сайт](https://remteh-by.github.io/remteh-remote-play/) · [Releases](https://github.com/remteh-by/remteh-remote-play/releases/tag/v0.9.0-desktop.1) · [Исходники](https://github.com/remteh-by/remteh-remote-play) | Десктоп 0.9.0 b30 с повторной проверкой соединения и копированием статусов. [Android 0.8.13 b38](https://github.com/remteh-by/remteh-remote-play/releases/tag/v0.8.13) остаётся отдельным выпуском. Для Linux доступны исходники |
| **X Play** | Xbox Remote Play launcher для macOS Apple Silicon и Ubuntu ARM64 | [Сайт](https://remteh-by.github.io/x-portal/) · [Releases](https://github.com/remteh-by/x-portal/releases/tag/v1.4.0) · [Исходники](https://github.com/remteh-by/x-portal) | 1.4.0 с быстрым выбором профиля и проверкой геймпада. Mac с локальной подписью без нотарификации. Проверка на консоли и Ubuntu ARM64 ещё предстоит |
| **DualSense Tester** | Наблюдения Android InputDevice API, профиль DualSense | [Исходники и инструкции](https://github.com/remteh-by/dualsense-tester) · [Releases](https://github.com/remteh-by/dualsense-tester/releases/tag/v1.3.0-preview.1) | 1.3.0 b8 с картой хода по шести осям, разбросом в покое и печатным отчётом. Отдельный APK с отладочной подписью |
| **Xbox Tester** | Аналогичная диагностика Android, профиль Xbox | [Исходники и инструкции](https://github.com/remteh-by/xbox-tester) · [Releases](https://github.com/remteh-by/xbox-tester/releases/tag/v1.3.0-preview.1) | 1.3.0 b8 с картой хода по шести осям, разбросом в покое и печатным отчётом. Отдельный APK с отладочной подписью |
| **Joy-Con Tester** | Android, доступные оси/кнопки Joy-Con | [Исходники и инструкции](https://github.com/remteh-by/joycon-tester) · [Releases](https://github.com/remteh-by/joycon-tester/releases/tag/v1.3.0-preview.1) | 1.3.0 b8 с картой хода по шести осям, разбросом в покое и печатным отчётом. Отдельный APK с отладочной подписью |
| **Mouse Tester** | Веб-инструмент: кнопки, колесо, события браузера, локальная история и отчёт | [Открыть онлайн](https://remteh-by.github.io/Mouse-Tester/) · [Releases](https://github.com/remteh-by/Mouse-Tester/releases/tag/v1.4.0) · [Исходники](https://github.com/remteh-by/Mouse-Tester) | 1.4.0 с графиком удержаний каждой кнопки, медианой и минимальной паузой. Частота событий браузера не измеряет частоту опроса USB |
| **Device Lab** | Локальная история, импорт и сравнение отчётов мыши, геймпада и телефона | [Открыть онлайн](https://remteh-by.github.io/Device-Lab/) · [Releases](https://github.com/remteh-by/Device-Lab/releases/tag/v0.3.0) · [Исходники](https://github.com/remteh-by/Device-Lab) | 0.3.0 с открытием двух JSON одновременно, поиском в истории и сводкой без личных полей. Работает локально |
| **PhoneCheck** | Android: локальные приёмочные проверки телефона, история и отчёт | [APK и исходники](https://github.com/remteh-by/Device-Lab/releases/tag/v0.3.0) · [Инструкция](https://github.com/remteh-by/Device-Lab/tree/main/phonecheck) | 0.3.0 b6 с очередью повторных проверок. APK устанавливается рядом с предыдущей версией. Реальные камера, звук, мотор и питание требуют проверки |

[Установка и автоматическое обновление в Ubuntu](https://github.com/remteh-by/Device-Lab/tree/main/ubuntu): Mouse Tester, Device Lab, X Play ARM64 и веб-проверка геймпадов. Пользовательский таймер сверяет SHA-256 и сохраняет предыдущую и запущенную версии; Deckivo использует свой механизм. Учебный desktop-tutorial не является продуктом.

## Проверки и ограничения

Все новые выпуски предварительные. APK PhoneCheck и трёх тестеров геймпадов используют отдельные идентификаторы с суффиксом .preview. Сохраните прежние приложения до экспорта истории. Измерения контроллеров в автоматических проверках имитировались. Проверки реальной консоли, физических геймпадов и телефонов в этом выпуске не проводились.

Не обещаем нулевую задержку, 4K, любую Ubuntu, все Mac или универсальную аппаратную калибровку. Версии, архитектуры, контрольные суммы, сертификаты и инструкции относятся к конкретному файлу из Releases. Поддержка ведётся через репозитории проектов; не прикладывайте токены, пароли, регистрации консолей и данные клиентов к публичным обращениям.

## Лицензии

Deckivo — AGPL-3.0 с условиями upstream/OpenSSL; X Play — MIT; три Android-тестера имеют собственную proprietary-лицензию. У Mouse Tester новая лицензия от имени владельца не назначалась. Смотрите LICENSE/COPYING соответствующего проекта. Наличие исходников и пожертвование не меняют лицензию автоматически.

RemTeh — независимые проекты, не официальные приложения Sony, Microsoft или Nintendo. Кнопок покупки на несуществующие магазины здесь нет.

## Поддержка разработки

На [странице RemTeh в Ko-fi](https://ko-fi.com/pavelzayats) можно выбрать разовую или ежемесячную поддержку. Перед оплатой проверьте выбранный режим. Все функции доступны без доната.
