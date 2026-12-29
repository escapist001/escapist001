# Данила Мазов · Fullstack-разработчик

Разрабатываю веб-приложения и сервисы на TypeScript, JavaScript и Python. В проектах ниже можно пройти путь от данных или внешнего события до результата в интерфейсе.

[Резюме на русском](https://escapist001.github.io/cv/) · [English CV](https://escapist001.github.io/cv/en.html)

## [Cartonist](https://escapist001.github.io/cartonist/) · Конструктор упаковки

<a href="https://escapist001.github.io/cartonist/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/cartonist.jpg">
    <img src="assets/cartonist.webp" alt="Открыть Cartonist. Плоская развёртка складывается в коробку чая Yuzu и раскрывается обратно." width="100%">
  </picture>
</a>

Задай размеры коробки, добавь свои картинки на любую из 13 деталей и проверь, как закроется крышка. Если развёртка больше листа A4, редактор разложит её на несколько листов с метками совмещения.

Для 3D-модели и печати я использую один чертёж в миллиметрах. В Three.js его рёбра задают оси сгиба, в PDF и SVG они превращаются в линии реза и сгиба. Картинки остаются в браузере.

**[Собрать коробку](https://escapist001.github.io/cartonist/)** · [Пример на одном A4](https://github.com/escapist001/cartonist/releases/download/v1.1.0/Yuzu-mini.pdf) · [Исходный код](https://github.com/escapist001/cartonist)

## [Pulsefold 2.0](https://escapist001.github.io/pulsefold/#AgBwDgACC1oAAgECAQIQQhBGAAACAAIAQgASNAAgICBgISRhIE0AQhAEEAIQEgQ-ABAIEEhAgBBCU29sYXIgRHJpZnSIAAUOBR0NKw05D0cPVh9kHw) · Музыкальная студия

<a href="https://escapist001.github.io/pulsefold/#AgBwDgACC1oAAgECAQIQQhBGAAACAAIAQgASNAAgICBgISRhIE0AQhAEEAIQEgQ-ABAIEEhAgBBCU29sYXIgRHJpZnSIAAUOBR0NKw05D0cPVh9kHw">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/pulsefold.jpg">
    <img src="assets/pulsefold.webp" alt="Открыть аранжировку Solar Drift. Пять цветных колец Pulsefold раздвигаются, показывая дорожки инструмента." width="100%">
  </picture>
</a>

Нажми пробел в демо. За восемь тактов к ритму добавятся бас, малый барабан и мелодия. Измени партии и отправь другу постер с QR-кодом. Он откроет твой трек в редакторе и сможет продолжить с того же места.

Я упаковал обе ритмические партии, микс и аранжировку до 16 тактов в саму ссылку. Звук синтезирует Web Audio API. Отдельный поток готовит MIDI, стереомикс и пять синхронных WAV-дорожек.

**[Сыграть Solar Drift](https://escapist001.github.io/pulsefold/#AgBwDgACC1oAAgECAQIQQhBGAAACAAIAQgASNAAgICBgISRhIE0AQhAEEAIQEgQ-ABAIEEhAgBBCU29sYXIgRHJpZnSIAAUOBR0NKw05D0cPVh9kHw)** · [Видео со звуком](https://github.com/escapist001/pulsefold/releases/download/v2.0.1/Pulsefold-2.mp4) · [Исходный код](https://github.com/escapist001/pulsefold)

## Другие проекты

- **OCPP Monitor.** Сервер телеметрии зарядных станций, симулятор OCPP 1.6 и дашборд с обновлениями по WebSocket. [Открыть дашборд](https://escapist001.github.io/ocpp-monitor/) · [Код и запуск](https://github.com/escapist001/ocpp-monitor)
- **Радар госзаказа.** Конвейер Python готовит открытый набор из 10 022 закупок. В React-дашборде можно сравнить регионы, заказчиков и результаты торгов. [Открыть радар](https://escapist001.github.io/edu-procurement/) · [Код и методика](https://github.com/escapist001/edu-procurement)
- **Планер для Telegram.** Бот распознаёт задачи на русском, рассчитывает даты и повторения. Демо использует тот же парсер прямо в браузере. [Попробовать парсер](https://escapist001.github.io/tg-planner/) · [Код бота и тесты](https://github.com/escapist001/tg-planner)
- **Пандарин.** Тренажёр китайского. В кейсе можно проследить, как собирается урок и как ответ меняет дату повторения карточки. [Посмотреть устройство урока](https://escapist001.github.io/cv/pandarin/)
