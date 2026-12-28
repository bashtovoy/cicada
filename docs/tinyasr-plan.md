# TinyASR для Intel Mac

Ветка `feat/tinyasr-intel` содержит экспериментальную интеграцию. Для сборки на Intel с установленным Rust запустите `scripts/build.sh`. Cargo собирает статическую библиотеку с оптимизацией для Broadwell. Если библиотеки и Cargo нет, сборка использует облачное распознавание. На Apple silicon по умолчанию работает системный движок.

## Первый запуск

Выберите язык в меню Cicada и начните прослушивание. Для первой загрузки нужен интернет. Английский, русский и украинский используют пакет `en-ru-uk`, французский и немецкий используют `fr-de`. Для автоматического определения всех пяти языков сначала установите оба пакета, выбрав по языку из каждого. Для каждого сеанса TinyASR нужен один язык. При смене языка Cicada перезапускает распознавание с сохранённым фрагментом звука.

Модели хранятся в `~/Library/Application Support/LiveSubs Dev/models/tinyasr/` для dev-сборки и в `LiveSubs/models/tinyasr/` для релизной. В репозитории весов нет. Для диагностики используйте `lsctl state:listen`. Поле `recognizer` показывает базовый движок. Настроенный сервер транскрипции может получать аудио даже при значении `tinyasr`. Перевод, заметки и устный перевод зависят от настроек внешних сервисов.

## Реализация

`AudioRouter` передаёт моно PCM Float32 с частотой 16 кГц в `TinyASRStream`. Через `CCicadaASR` данные поступают в Rust. Для живых субтитров используются два потока, low_cpu и beam 1. Для обработки отдельных клипов используется beam 4. На Intel модуль распознавания говорящих использует CPU.

Ветка включает исходный код [TinyASR](../rust/vendor/tinyasr/LICENSE) и обёртку [cicada-asr](../rust/cicada-asr/Cargo.toml) под GPL-3.0-or-later. Модели также опубликованы под GPL. Исходная лицензия Cicada сохранена. Эта ветка предназначена для разработки, готовый дистрибутив здесь не публикуется.

## Источники

- [TinyASR README и benchmark](https://github.com/dkaraush/tinyasr)
- [C API: потоковое распознавание и ограничения языкового выбора](https://raw.githubusercontent.com/dkaraush/tinyasr/main/include/tinyasr.h)
- [C API tinylid](https://raw.githubusercontent.com/dkaraush/tinyasr/main/include/tinylid.h)
- [Карточка TinyASR и лицензия моделей](https://huggingface.co/TelegramMessenger/TinyASR)
