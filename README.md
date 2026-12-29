# Данила Мазов · Fullstack-разработчик

Пишу на TypeScript и Python, работаю с Vue, React и Ruby on Rails. В «Артисе» руководил IT-отделом и разработал систему мониторинга зарядных станций.

**[Галерея девяти проектов](https://escapist001.github.io/cv/lab/)** · [Резюме на русском](https://escapist001.github.io/cv/) · [English CV](https://escapist001.github.io/cv/en.html)

## [Cartonist](https://escapist001.github.io/cartonist/) · Конструктор упаковки

<a href="https://escapist001.github.io/cartonist/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/cartonist.jpg">
    <img src="assets/cartonist.webp" alt="В редакторе Cartonist из плоской развёртки складывается коробка чая Yuzu" width="100%">
  </picture>
</a>

Коробку со своим дизайном можно сложить в 3D, распечатать и собрать дома. Модель в Three.js и развёртку в PDF я строю по одному чертежу, чтобы сгибы совпадали.

**[Собрать коробку](https://escapist001.github.io/cartonist/)** · [Развёртка на A4 (PDF)](https://github.com/escapist001/cartonist/releases/download/v1.1.0/Yuzu-mini.pdf) · [Код](https://github.com/escapist001/cartonist)

## [Pulsefold 2.0](https://escapist001.github.io/pulsefold/#AgBwDgACC1oAAgECAQIQQhBGAAACAAIAQgASNAAgICBgISRhIE0AQhAEEAIQEgQ-ABAIEEhAgBBCU29sYXIgRHJpZnSIAAUOBR0NKw05D0cPVh9kHw) · Музыкальная студия

<a href="https://escapist001.github.io/pulsefold/#AgBwDgACC1oAAgECAQIQQhBGAAACAAIAQgASNAAgICBgISRhIE0AQhAEEAIQEgQ-ABAIEEhAgBBCU29sYXIgRHJpZnSIAAUOBR0NKw05D0cPVh9kHw">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/pulsefold.jpg">
    <img src="assets/pulsefold.webp" alt="В Pulsefold пять колец показывают партии инструментов в треке Solar Drift" width="100%">
  </picture>
</a>

Я написал синтезатор на Web Audio API и уместил в одной ссылке до 16 тактов музыки. По ней открывается копия трека, где можно поменять бас или дописать мелодию.

**[Открыть Solar Drift](https://escapist001.github.io/pulsefold/#AgBwDgACC1oAAgECAQIQQhBGAAACAAIAQgASNAAgICBgISRhIE0AQhAEEAIQEgQ-ABAIEEhAgBBCU29sYXIgRHJpZnSIAAUOBR0NKw05D0cPVh9kHw)** · [Видео со звуком](https://github.com/escapist001/pulsefold/releases/download/v2.0.1/Pulsefold-2.mp4) · [Код](https://github.com/escapist001/pulsefold)

## [Ridgecut](https://escapist001.github.io/ridgecut/) · Маршруты в 3D

<a href="https://escapist001.github.io/ridgecut/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/ridgecut.jpg">
    <img src="assets/ridgecut.webp" alt="Маршрут на склоне Маттерхорна и связанный с ним профиль высот в Ridgecut" width="100%">
  </picture>
</a>

Из записи с часов можно сделать ролик о походе, подписать перевалы и обрезать участок у дома. Рельеф я строю в Three.js, а видео собираю через WebCodecs прямо в браузере. GPX остаётся на твоём устройстве.

**[Повернуть Маттерхорн](https://escapist001.github.io/ridgecut/)** · [Пример проекта](https://github.com/escapist001/ridgecut/releases/download/v1.1.0/Matterhorn.ridgecut) · [Ролик, 6 с](https://github.com/escapist001/ridgecut/releases/download/v1.0.0/Matterhorn.mp4) · [Код](https://github.com/escapist001/ridgecut)

## [Штрихпара 2.0](https://escapist001.github.io/shtrikhpara/#/scenes/diafragma) · Проверка инструкций

<a href="https://escapist001.github.io/shtrikhpara/#/scenes/diafragma">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/shtrikhpara.jpg">
    <img src="assets/shtrikhpara.webp" alt="У камеры расходятся линзы, лепестки диафрагмы и сменное кольцо объектива" width="100%">
  </picture>
</a>

В объективе заменили кольцо 4 мм на 6 мм. Штрихпара показывает, как это повлияет на сборку и какие шаги инструкции нужно проверить. Алгоритм сравнения я написал на Go и собрал для браузера через WebAssembly.

**[Разобрать объектив](https://escapist001.github.io/shtrikhpara/#/scenes/diafragma)** · [Пробная сборка](https://escapist001.github.io/shtrikhpara/#/projects/diafragma/manual?run=1) · [Сверить ведомости](https://escapist001.github.io/shtrikhpara/#/projects/perelist/reviews?from=R1&to=R2&part=slot-12) · [Код](https://github.com/escapist001/shtrikhpara)

## [OCPP Monitor](https://escapist001.github.io/ocpp-monitor/) · Зарядные станции

<a href="https://escapist001.github.io/ocpp-monitor/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/ocpp-monitor.jpg">
    <img src="assets/ocpp-monitor.webp" alt="На дисплее зарядной станции меняется шкала мощности" width="100%">
  </picture>
</a>

Чтобы проверить, как сервер отреагирует на обрыв связи, я написал на Python симулятор зарядных станций. В демо видно, как меняется мощность и когда в последний раз отвечала каждая станция.

**[Открыть демо](https://escapist001.github.io/ocpp-monitor/)** · [Как устроен сервер](https://escapist001.github.io/cv/cases/ocpp.html) · [Код](https://github.com/escapist001/ocpp-monitor)

## [Радар госзаказа](https://escapist001.github.io/edu-procurement/) · Аналитика закупок

<a href="https://escapist001.github.io/edu-procurement/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/edu-procurement.jpg">
    <img src="assets/edu-procurement.webp" alt="Луч радара проходит по отметкам на круговой шкале. В выборке 10 022 закупки" width="100%">
  </picture>
</a>

Собрал на Python данные о 10 022 закупках из ЕИС. Для 2 448 из них нашёл в протоколах цены победителей и показал на карте, где сильнее снижалась начальная цена.

**[Открыть карту](https://escapist001.github.io/edu-procurement/)** · [Пример расчёта](https://escapist001.github.io/cv/cases/radar.html) · [Код](https://github.com/escapist001/edu-procurement)

## [Планер](https://escapist001.github.io/tg-planner/) · Бот для Telegram

<a href="https://escapist001.github.io/tg-planner/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/tg-planner.jpg">
    <img src="assets/tg-planner.webp" alt="В планере появляются отметки о выполненных задачах, затем календарь перелистывается" width="100%">
  </picture>
</a>

«Каждый вторник в 10 проверить сборку» превращается в задачу с еженедельным напоминанием. В браузере работает тот же парсер на JavaScript, который я написал для бота.

**[Составить расписание](https://escapist001.github.io/tg-planner/)** · [Настроить бота](https://github.com/escapist001/tg-planner/blob/main/SETUP.md) · [Код](https://github.com/escapist001/tg-planner)

## [中文](https://escapist001.github.io/chinese/) · Китайский для начинающих

<a href="https://escapist001.github.io/chinese/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/chinese.jpg">
    <img src="assets/chinese.webp" alt="Карточки с иероглифами 中文 и четыре варианта произношения слога ma" width="100%">
  </picture>
</a>

Чтобы услышать разницу между mā и mǎ, полезно увидеть, как меняется высота голоса. Для тренажёра я сделал студию тонов на Web Audio API. Микрофон нужен только для упражнения, запись остаётся в браузере.

**[Открыть тренажёр](https://escapist001.github.io/chinese/)** · [Тоны на слух](https://escapist001.github.io/chinese/#/dictation/tones) · [Попробовать фонетику](https://escapist001.github.io/chinese/#/pinyin) · [Код](https://github.com/escapist001/chinese)

## [CV](https://escapist001.github.io/cv/) · Интерактивное резюме

<a href="https://escapist001.github.io/cv/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/cv.jpg">
    <img src="assets/cv.webp" alt="Разрез модели с алюминиевой крышкой, стеклом и эмалированным корпусом" width="100%">
  </picture>
</a>

Для сайта с резюме я смоделировал в Blender механизм из алюминия, стекла и эмали. В Three.js его можно разобрать и посмотреть, как движется каретка внутри.

**[Открыть резюме](https://escapist001.github.io/cv/)** · [English CV](https://escapist001.github.io/cv/en.html) · [Код](https://github.com/escapist001/cv)
