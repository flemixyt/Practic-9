---
Title: "Практическая работа #9: Асинхронное программирование в Dart"
Discipline: "Разработка мобильных приложений"
Tags: [dart, async, future, stream, stream-controller, mixins, isolates, event-loop, flutter]
---

# 📋 ПРАКТИЧЕСКАЯ РАБОТА №9 @flemixyt: "Асинхронное программирование в Dart (Event Loop, Future, Stream, Isolates)"

> [!NOTE]
> **Цель работы:** Глубоко освоить неблокирующую модель выполнения программ в Dart. Изучить архитектуру цикла событий (Event Loop), очереди микротасок и событий, работу с отложенными результатами (`Future`, `async/await`), реактивную обработку непрерывных потоков данных (`Stream`, `StreamController`, `async*`), а также параллельные вычисления в изолированных потоках памяти (`Isolates`).

---

## 📋 Содержание

1. [Модель параллелизма Dart: однопоточность и Event Loop](#1-модель-параллелизма-dart-однопоточность-и-event-loop)
2. [Тема 1. Отложенные вычисления: Future API и синтаксис async/await](#тема-1-отложенные-вычисления-future-api-и-синтаксис-asyncawait)
3. [Тема 2. Непрерывные потоки: Stream API и генераторы async\*](#тема-2-непрерывные-потоки-stream-api-и-генераторы-async)
4. [Тема 3. Реактивное управление: StreamController и StreamTransformer](#тема-3-реактивное-управление-streamcontroller-и-streamtransformer)
5. [Тема 4. Истинная многопоточность: Изоляты (Isolates) и Isolate.run](#тема-4-истинная-многопоточность-изоляты-isolates-и-isolaterun)
6. [50 Смешанных заданий по асинхронной разработке (Mobile Async Focus)](#50-смешанных-заданий-по-асинхронной-разработке)

---

## 50 Смешанных заданий по асинхронной разработке

Задания охватывают реальные сценарии клиентской мобильной разработки (REST API, WebSocket, фоновые очереди, кэширование, датчики, архитектура MVI/BLoC).

### Блок 1: Сетевые запросы, таймеры и Future

1. **Имитатор HTTP GET запроса:** Напишите функцию `fetchData(String url)`, возвращающую JSON через 1200 мс с обработкой статусов 200, 404 и 500.
<img width="1718" height="857" alt="image" src="https://github.com/user-attachments/assets/f8027b26-1257-4e68-abd9-16063ef8983f" />

2. **Экспоненциальная задержка (Exponential Backoff):** Реализуйте повтор сетевого запроса с прогрессирующей паузой: 1с, 2с, 4с, 8с при возникновении `SocketException`.
<img width="1716" height="863" alt="image" src="https://github.com/user-attachments/assets/0be9b8d9-b837-46e7-bc31-c18146af6430" />

3. **Параллельная загрузка медиафайлов:** Скачайте метаданные для 5 картинок одновременно через `Future.wait()`, ограничив параллелизм до 2 одновременных вызовов.
<img width="1717" height="853" alt="image" src="https://github.com/user-attachments/assets/d9c53b90-a091-451c-b2d0-35da3d914c6d" />

4. **Валидатор доступности сервера (Ping):** Отправьте пинг-запросы к трем зеркалам и верните URL первого ответившего сервера (`Future.any`).
<img width="1716" height="861" alt="image" src="https://github.com/user-attachments/assets/73014649-97cf-4d7f-8d05-0fc7e2b0edc3" />

5. **Прерываемый запрос по таймауту:** Оберните вызов длительного сохранения профиля в таймаут 3 секунды с аварийным прерыванием операции.
<img width="1717" height="860" alt="image" src="https://github.com/user-attachments/assets/7f5b3966-6d86-439e-ae41-ac08c1a1c77b" />

6. **Очередь последовательного выполнения (Async Queue):** Спроектируйте класс, выполняющий поступающие асинхронные задачи строго по очереди друг за другом (FIFO).
<img width="1716" height="860" alt="image" src="https://github.com/user-attachments/assets/c97a8975-e38d-4dcc-9469-b7c1110b8adc" />

7. **Асинхронный замер времени выполнения:** Напишите утилиту `benchmark(Future Function() task)`, замеряющую точное время выполнения асинхронного блока в миллисекундах (`Stopwatch`).
<img width="1717" height="859" alt="image" src="https://github.com/user-attachments/assets/aa291c90-d926-4d81-b894-01c8fd6f2866" />

8. **Ленивый асинхронный синглтон:** Реализуйте инициализацию конфигурации приложения `AppConfig.getInstance()`, выполняющую чтение данных из асинхронного источника ровно один раз.
<img width="1715" height="858" alt="image" src="https://github.com/user-attachments/assets/19f12f47-2ac7-4dbe-b85a-de7828056737" />

9. **Параллельное слияние локального и сетевого кэша:** Запустите чтение локальной базы SQLite и сетевой вызов одновременно, вернув локальные данные, если сеть не успела ответить за 300 мс.
<img width="1718" height="856" alt="image" src="https://github.com/user-attachments/assets/222a31e7-1914-47b6-b7c0-ccec6ad65adb" />

10. **Асинхронный дебаунсер (Debounce):** Напишите функцию, откладывающую выполнение сетевого поиска на 400 мс и сбрасывающую таймер при каждом новом нажатии клавиши.
<img width="1718" height="858" alt="image" src="https://github.com/user-attachments/assets/fce9a4c9-5476-4c1d-a873-0bcc76b4128d" />

### Блок 2: Потоковые данные, датчики и Stream API

11. **Слушатель котировок криптовалют:** Смоделируйте WebSocket-поток, передающий случайную цену биткоина раз в 200 мс, и отфильтруйте всплески более 5%.
<img width="1718" height="857" alt="image" src="https://github.com/user-attachments/assets/44038869-07d5-46e6-b228-82c7d2403e52" />

12. **Стриминг прогресса скачивания файла:** Напишите асинхронный генератор `async*`, передающий процент загрузки от 0% до 100% с шагом в 10% каждые 300 мс.
<img width="1720" height="858" alt="image" src="https://github.com/user-attachments/assets/f704bd6f-4dd6-496f-825d-0ffbc9a9ca26" />

13. **Объединение двух потоков (Merge):** Создайте функцию, объединяющую события из потока геолокации и потока компаса в единый поток навигации.
<img width="1716" height="864" alt="image" src="https://github.com/user-attachments/assets/24ac43bf-6f97-4d84-8afc-e752421a2d6f" />

14. **Дросселирование потока (Throttle):** Реализуйте оператор, пропускающий не более одного клика по кнопке в секунду из непрерывного потока нажатий.
<img width="1720" height="856" alt="image" src="https://github.com/user-attachments/assets/91275974-b4a3-4064-bcd2-28907399719f" />

15. **Поток шагов акселерометра:** Сгенерируйте поток показаний ускорения по трем осям, подсчитывающий число шагов при превышении порогового значения.
<img width="1717" height="857" alt="image" src="https://github.com/user-attachments/assets/74f436d0-5b4c-4f90-a7fa-2e3a13a71b1d" />

16. **Автоматическое переподключение потока (Reconnection):** Напишите слушатель стрима чата, который при возникновении ошибки автоматически пересоздает подписку через 2 секунды.
<img width="1713" height="860" alt="image" src="https://github.com/user-attachments/assets/bc413748-7f84-4d42-ac14-dcc9ddfff40a" />

17. **Буферизация потока пачками (Buffer / Chunk):** Накапливайте события кликов в список и отдавайте их пачками по 5 штук или раз в 3 секунды.
<img width="1716" height="857" alt="image" src="https://github.com/user-attachments/assets/64afac26-d0bd-4b3b-8c0f-75cedc48a510" />

18. **Поток обратного отсчета для OTP-кода:** Создайте стрим таймера на 60 секунд для экрана ввода SMS с уведомлением о завершении срока жизни кода.
<img width="1718" height="862" alt="image" src="https://github.com/user-attachments/assets/2d201a66-abfb-4e11-94cf-a36f6f1d4be7" />

19. **Потоковый калькулятор скользящего среднего:** Спроектируйте стрим, принимающий числа и отдающий скользящее среднее значение последних 5 измерений.
<img width="1714" height="852" alt="image" src="https://github.com/user-attachments/assets/16573508-bd09-4b82-bfa8-1245de2dcdd3" />

20. **Преобразование Stream в Future:** Извлеките последнее значение из конечного потока с помощью метода `stream.last`.
<img width="1718" height="861" alt="image" src="https://github.com/user-attachments/assets/6cd3939a-ae16-4fcf-8126-9a8963a237c0" />

### Блок 3: Реактивные шины событий и StreamController

21. **Шина глобальных событий (EventBus):** Создайте синглтон `EventBus` на базе широковещательного `StreamController` для обмена событиями между несвязанными экранами.
<img width="1716" height="857" alt="image" src="https://github.com/user-attachments/assets/78209b08-e05c-462a-80a7-5658eeb70ed2" />

22. **Реактивная корзина интернет-магазина:** Реализуйте класс `CartStore`, транслирующий в стрим текущее количество товаров и итоговую сумму при вызовах `add()` и `remove()`.
<img width="1717" height="851" alt="image" src="https://github.com/user-attachments/assets/3b7d36df-da5b-4331-8974-256e4b17f9ee" />

23. **Счетчик непрочитанных сообщений:** Спроектируйте контроллер бейджа уведомлений, увеличивающий счетчик при новых событиях и сбрасывающий его в ноль при прочтении.
<img width="1714" height="858" alt="image" src="https://github.com/user-attachments/assets/ea05f9f8-4c1b-46b9-bc29-464e2ff056dc" />

24. **Управление состоянием аудиоплеера:** Реализуйте `AudioPlayerBloc` со стримом состояний: `PlayerStopped`, `PlayerPlaying(track)`, `PlayerPaused`.
<img width="1717" height="861" alt="image" src="https://github.com/user-attachments/assets/5f7757dd-92b8-4174-a000-338c7e33694d" />

25. **Контроллер бесконечной ленты (Pagination Stream):** Спроектируйте стрим, подгружающий следующую страницу новостей при передаче события `LoadNextPage`.
<img width="1722" height="860" alt="image" src="https://github.com/user-attachments/assets/1ad2967d-d9e9-47bf-b66c-1a109f831d1e" />

26. **Реактивный переключатель темной темы:** Создайте менеджер темы приложения, отдающий `ThemeMode.dark` или `ThemeMode.light` через `BehaviorSubject`-подобный контроллер.
<img width="1714" height="858" alt="image" src="https://github.com/user-attachments/assets/e5d9a4cd-145f-40fa-b68a-fb65503ac44b" />

27. **Слушатель сетевого статуса (Connectivity Stream):** Контроллер, транслирующий изменения подключения (`WiFi`, `Cellular`, `None`) во все подписанные модули.
<img width="1715" height="863" alt="image" src="https://github.com/user-attachments/assets/775c6967-1c94-4747-978f-ea48f0524ed3" />

28. **Защита контроллера от утечек памяти (Auto-Dispose):** Напишите класс с механизмом проверки наличия подписчиков и автоматическим вызовом `close()` при обнулении слушателей.
<img width="1716" height="861" alt="image" src="https://github.com/user-attachments/assets/145d99e9-bd4a-4cca-bce4-c918f1d29cd8" />

29. **Валидация формы регистрации на стримах:** Создайте два потока для полей Email и Пароль, объедините их через `Rx.combineLatest`-подобную логику и отдавайте флаг активности кнопки `isSubmitEnabled`.
<img width="1718" height="856" alt="image" src="https://github.com/user-attachments/assets/975cd1e0-047e-4ddd-87e8-9ec0b78cd51c" />

30. **Потоковый логгер крашей:** Направляйте все неотловленные ошибки приложения через `StreamController` в фоновый модуль отправки аналитики.
<img width="1721" height="859" alt="image" src="https://github.com/user-attachments/assets/68d195d7-99cf-4ce4-8203-4abbf6a3ea83" />

### Блок 4: Изоляты и ресурсоемкие параллельные задачи

31. **Фоновая генерация миниатюр (Thumbnail Generator):** Обработайте массив байтов изображения в `Isolate.run()`, изменив его размер и вернув сжатый массив.
<img width="1719" height="853" alt="image" src="https://github.com/user-attachments/assets/ddbf099d-1301-45ec-82c8-105457cd1548" />

32. **Шифрование базы заметок:** Выполните шифрование большого текстового файла по алгоритму XOR / AES в параллельном изоляте без просадки FPS.
<img width="1715" height="856" alt="image" src="https://github.com/user-attachments/assets/380a5e30-6921-487a-9c4a-ffe87028586d" />

33. **Полнотекстовый поиск по 100 000 документов:** Передайте поисковый запрос и список документов в фоновый изолят, вернув 10 наиболее релевантных совпадений.
<img width="1715" height="858" alt="image" src="https://github.com/user-attachments/assets/1c1a7378-bcd4-4a68-9ae3-33ea532c6a81" />

34. **Парсинг тяжелого GeoJSON карты города:** Распарсите координаты полигонов районов города в фоновом потоке памяти и верните готовые структуры данных.
<img width="1714" height="863" alt="image" src="https://github.com/user-attachments/assets/36112b33-634c-457c-a244-156509be79b1" />

35. **Сжатие логов в ZIP-архив:** Смоделируйте упаковку текстовых журналов в сжатый архив через изолят перед отправкой в техподдержку.
<img width="1714" height="865" alt="image" src="https://github.com/user-attachments/assets/419c8f86-604b-49db-9fe4-aa39d8ebda71" />

36. **Двусторонний пул воркеров (Worker Pool):** Создайте менеджер из двух постоянно работающих изолятов, распределяющий между ними математические задачи.
<img width="1719" height="860" alt="image" src="https://github.com/user-attachments/assets/b704d4a4-c8cf-4a5c-abab-ebb4e757f2fa" />

37. **Генерация PDF-отчета:** Сформируйте текстовую структуру финансового отчета за год в параллельном изоляте.
<img width="1716" height="860" alt="image" src="https://github.com/user-attachments/assets/46389f50-0619-40b4-a130-8002931a6b34" />

38. **Сортировка массива из 1 000 000 чисел:** Сравните время сортировки массива в главном потоке и в отдельном изоляте.
<img width="1718" height="863" alt="image" src="https://github.com/user-attachments/assets/8148620f-65e1-4f8b-97ba-7f6cf8995588" />

39. **Конвертер аудио-семплов:** Смоделируйте преобразование массива сырых аудио-семплов в изоляте.
<img width="1717" height="863" alt="image" src="https://github.com/user-attachments/assets/726bf366-d1ac-4e90-aed1-8185072294fa" />

40. **Безопасная передача больших объектов (TransferableTypedData):** Передайте большой бинарный буфер между изолятами без затратного копирования памяти.
<img width="1716" height="861" alt="image" src="https://github.com/user-attachments/assets/0e61927e-dadd-477b-909f-43a2fa1fe4d9" />

### Блок 5: Сложные асинхронные архитектуры и отказоустойчивость

41. **Отмена сетевой операции через CancelToken:** Реализуйте класс токена отмены, выбрасывающий `CancellationException` при прерывании пользователем ухода со страницы.
<img width="1722" height="859" alt="image" src="https://github.com/user-attachments/assets/544c6c28-ff1b-4623-9ac5-66cef607c47e" />

42. **Репликация базы данных с разрешением конфликтов:** Синхронизируйте две асинхронные очереди изменений с временными метками (Timestamps).
<img width="1716" height="859" alt="image" src="https://github.com/user-attachments/assets/856a36cc-1b2c-4b31-886e-0c4a5c6588ae" />

43. **Асинхронная очередь сохранения офлайн-заказов:** Сохраняйте оформленные без интернета заказы в локальную очередь и автоматически отправляйте их по одному при восстановлении сети.
<img width="1718" height="855" alt="image" src="https://github.com/user-attachments/assets/19998667-735c-4d45-818e-7891aef1a26e" />

44. **Паттерн Circuit Breaker:** Реализуйте защиту от падения сервера: если 5 запросов подряд завершились ошибкой, переведите сервис в режим «Разрыв цепи» на 30 секунд.
<img width="1718" height="860" alt="image" src="https://github.com/user-attachments/assets/e34e3fa7-0f68-44fb-8911-79cf33f84380" />

45. **Асинхронный семафор (Rate Limiter):** Ограничьте число одновременных сетевых обращений к API до 3 параллельных потоков.
<img width="1716" height="859" alt="image" src="https://github.com/user-attachments/assets/e8705148-48e6-454a-b37f-3b05c69325a9" />

46. **Гонка состояний при быстром вводе (Race Condition Fix):** Защитите поисковую строку: гарантируйте, что старый медленный ответ сервера не перезапишет новый быстрый ответ.
<img width="1718" height="865" alt="image" src="https://github.com/user-attachments/assets/6a09b95d-98ab-48c0-b0a5-1c0a958e7b57" />

47. **Слушатель жизненного цикла приложения:** Свяжите события сворачивания приложения с мгновенной приостановкой всех активных `StreamSubscription`.
<img width="1719" height="858" alt="image" src="https://github.com/user-attachments/assets/b327e44e-8652-4b16-b5a8-327d97438964" />

48. **Конечный автомат асинхронной синхронизации:** Реализуйте переключение стейтов `Idle` -> `Syncing(progress)` -> `Success` -> `Error` с защитой от повторного запуска во время синхронизации.
<img width="1713" height="862" alt="image" src="https://github.com/user-attachments/assets/85a8ae1c-9d67-4c67-bc7d-a9e7cf40ff0e" />

49. **Многоуровневый кэш (Memory -> Disk -> Network):** Спроектируйте функцию, последовательно проверяющую быструю оперативную память, затем локальный диск и только потом идущую в сеть.
<img width="1718" height="857" alt="image" src="https://github.com/user-attachments/assets/207de637-912f-470a-81d7-cfc75ab74670" />

50. **Итоговый реактивный модуль финансового терминала (Production Architecture):**
<img width="1716" height="860" alt="image" src="https://github.com/user-attachments/assets/c6ba9525-a824-4b0f-af62-eda5ee9b6c4b" />

    - Подключите непрерывный поток биржевых котировок через WebSocket-имитатор.
    - Передайте расчет скользящей волатильности в параллельный изолят (`Isolate.run`).
    - Ограничьте частоту обновления графического экрана до 60 кадров/сек с помощью троттлинга.
    - Реализуйте автоматическое восстановление соединения при обрыве и безопасный вызов `dispose()` для всех контроллеров и подписок.

---
