# youtube-alarm

Будильник для Android с музыкой из YouTube, выбором фрагмента и заданиями для выключения. Общаемся по-русски.

- Требования и порядок работ: `docs/requirements.md`
- Аналоги, ограничения Android и YouTube, модели: `docs/research.md`
- Макеты экранов: `docs/mockups.html`

## Состояние

Кода ещё нет. Следующий шаг — первый в порядке работ: телефон подключён по USB к компьютеру владельца, его модель, чип и версия Android неизвестны.

```bash
adb devices
adb shell "getprop ro.product.manufacturer; getprop ro.product.model; getprop ro.soc.manufacturer; getprop ro.soc.model; getprop ro.build.version.release; getprop ro.build.version.sdk"
```

Потом минимальная тестовая сборка, которая скачивает звук по ссылке. Остальной код начинать после того, как скачивание проверено на телефоне.

## Предполагаемый стек

Kotlin, Jetpack Compose, Room, WorkManager, Media3, youtubedl-android. minSdk 31, уточнить по телефону.

## Правила

- В момент звонка не обращаться к сети: играет только локальный файл, встроенная мелодия есть всегда.
- Скачивание с YouTube держать за отдельным интерфейсом, чтобы источник можно было заменить.
- Телефон личный: не удалять с него данные и чужие приложения, перезагружать только с согласия владельца.
