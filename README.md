# Данила Мазов · Fullstack-разработчик

Разрабатываю веб-приложения и сервисы на TypeScript, JavaScript и Python. В проектах ниже можно пройти путь от данных или внешнего события до результата в интерфейсе.

[Резюме на русском](https://escapist001.github.io/cv/) · [English CV](https://escapist001.github.io/cv/en.html)

## [Pulsefold](https://escapist001.github.io/pulsefold/) · 3D-драм-машина в браузере

Нарисуй два ритма на кольцах и двигай ползунок между A и B. Общие удары сохраняют пульс, а остальные плавно появляются и затихают. Отправь другу постер с QR-кодом. По нему откроется редактор с обоими ритмами и твоими настройками микшера, чтобы друг мог сделать ремикс.

<a href="https://escapist001.github.io/pulsefold/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/pulsefold.jpg">
    <img src="assets/pulsefold.webp" alt="Открыть Pulsefold. Пять колец драм-машины раздвигаются в 3D, справа видны микшер и ползунок A/B." width="100%">
  </picture>
</a>

Собрал инструмент на TypeScript и React. За объёмную модель отвечает Three.js, за синтез звука — Web Audio API. Готовый ритм можно скачать в WAV или разобрать на пять дорожек в MIDI.

**[Играть в браузере](https://escapist001.github.io/pulsefold/)** · [Исходный код](https://github.com/escapist001/pulsefold) · [Видео со звуком](https://github.com/escapist001/pulsefold/releases/tag/v1.0.0)

## Другие проекты

- **OCPP Monitor.** Сервер телеметрии зарядных станций, симулятор OCPP 1.6 и дашборд с обновлениями по WebSocket. [Открыть дашборд](https://escapist001.github.io/ocpp-monitor/) · [Код и запуск](https://github.com/escapist001/ocpp-monitor)
- **Радар госзаказа.** Конвейер Python готовит открытый набор из 10 022 закупок. В React-дашборде можно сравнить регионы, заказчиков и результаты торгов. [Открыть радар](https://escapist001.github.io/edu-procurement/) · [Код и методика](https://github.com/escapist001/edu-procurement)
- **Планер для Telegram.** Бот распознаёт задачи на русском, рассчитывает даты и повторения. Демо использует тот же парсер прямо в браузере. [Попробовать парсер](https://escapist001.github.io/tg-planner/) · [Код бота и тесты](https://github.com/escapist001/tg-planner)
- **Пандарин.** Тренажёр китайского. В кейсе можно проследить, как собирается урок и как ответ меняет дату повторения карточки. [Посмотреть устройство урока](https://escapist001.github.io/cv/pandarin/)
