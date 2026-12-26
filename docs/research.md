# Что выяснили до начала разработки

Собрано 26 декабря 2026 года.

## Аналоги

| Приложение | Музыка | Выключение | Чего не хватает |
|---|---|---|---|
| [AlarmClockXtreme](https://github.com/SysAdminDoc/AlarmClockXtreme) (Apache 2.0) | YouTube: поиск и ссылка, Spotify, радио | 30 заданий, цепочки, повторная проверка | Не нашли в коде выбора фрагмента и плейлистов YouTube, нет русского |
| [YtAlarm](https://github.com/turtton/YtAlarm) (GPL-3.0) | YouTube: поток, скачивание, импорт плейлистов | Задания в описании не упомянуты | Задания, выбор фрагмента |
| [Alarmy](https://alar.my/en/blog/how-to-choose-alarmy-mission) | YouTube не проверен | Примеры, память, тряска, приседания, шаги, QR, фото, текст, цепочки | Закрытый код |
| [Sleep as Android](https://sleep.urbandroid.org/) | Spotify, радио | Примеры, счёт овец, тряска, QR, NFC | YouTube не нашли |
| [Google Часы](https://support.google.com/clock/answer/2840926) | YouTube Music, только с Premium | Обычная кнопка | Задания, фрагмент |
| [Chrono](https://github.com/vicolo-dev/chrono) (GPL-3.0) | Мелодии с телефона | Примеры, текст, последовательность | YouTube |

AlarmClockXtreme смотрели по исходному коду (коммит `cf20644`), Alarmy, Sleep as Android и Google Часы только по результатам поиска.

Что смотреть в AlarmClockXtreme: `app/src/play/.../service/PlayYouTubeAudioDownloader.kt` (yt-dlp получает адрес потока, OkHttp скачивает, движок обновляется с проверкой SHA-256) и пакет `directboot` (звонок до разблокировки). При переносе кода сохранять указание авторства и лицензии.

## Android

- `setAlarmClock()` срабатывает точно и выводит телефон из режима экономии. При выключении телефона будильники сбрасываются, их надо ставить заново. [Документация](https://developer.android.com/training/scheduling/alarms)
- `USE_EXACT_ALARM` есть с API 33, выдаётся сразу. На API 31–32 нужен `SCHEDULE_EXACT_ALARM`.
- Точный будильник может запускать foreground-сервис из фона. [Документация](https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start)
- При target API 35+ сервис `mediaPlayback` нельзя запустить из `BOOT_COMPLETED`. Обход: после перезагрузки ставить новый точный будильник на несколько секунд вперёд. [Документация](https://developer.android.com/develop/background-work/services/fgs/service-types)
- Android 17 молча глушит фоновый звук. При target API 37 нужны разрешение на точные будильники и `USAGE_ALARM`. [Документация](https://developer.android.com/about/versions/17/changes/bg-audio)
- До первой разблокировки доступно только device-encrypted хранилище. [Документация](https://developer.android.com/privacy-and-security/direct-boot)
- Полноэкранное уведомление разрешено будильникам по умолчанию. Как это работает при установке по USB, не подтверждено: проверять `canUseFullScreenIntent()`.

## YouTube

- [Правила для разработчиков](https://developers.google.com/youtube/terms/developer-policies-guide) запрещают скачивание и отделение звука.
- yt-dlp для полной поддержки YouTube требует `yt-dlp-ejs` и движок JavaScript (deno, node, bun или QuickJS). Есть ли он в youtubedl-android 0.18.1, не проверено.
- Некоторые клиенты YouTube требуют PO-токены, без них возможны ошибки 403.
- youtubedl-android и NewPipeExtractor под GPL-3.0. Репозиторий под Apache 2.0, но собранный с ними APK при раздаче подпадает под условия GPL-3.0.
- Само скачивание ещё не пробовали.

## Выбор фрагмента и NPU

- Версия 1 без модели: пропустить тишину и вступление, найти повторяющийся громкий участок, стартовать за несколько тактов до него.
- Версия 2: [Beat This](https://github.com/CPJKU/beat_this), малая модель 8,1 МБ, код и веса под MIT. Находит доли и начала тактов, припев не ищет.
- [All-In-One](https://github.com/mir-aidj/all-in-one) размечает припевы, но сначала разделяет песню на инструменты, для телефона тяжело.
- [Pop Music Highlighter](https://github.com/remyhuang/pop-music-highlighter): TensorFlow 1.2, веса CC BY-NC 4.0.
- NPU подключать, только если разметка трека на процессоре дольше минуты. [LiteRT](https://developers.google.com/edge/litert/next/npu) поддерживает NPU с Android 12, в том числе на Qualcomm и MediaTek.
