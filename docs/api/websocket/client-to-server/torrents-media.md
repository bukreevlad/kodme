# torrents-media — торренты

События раздела `[torrents-media]` — коллекция торрентов (вкладка «Торренты»
раздела «Видео»). Основной объект — [Torrent](../../objects/torrent.md).

**Доступ.** Торрент видит его владелец и пользователь из шаринга (а при
соответствующей настройке сервера — все пользователи инстанса); удалять
может только владелец.

## `[torrents-media]: add torrent` — добавить торрент

```json
{ "source": "magnet:?xt=urn:btih:...", "source_type": "magnet", "files": [0, 2] }
```

| Поле | Тип | По умолчанию | Описание |
| --- | --- | --- | --- |
| `source` | `string` | — | magnet-ссылка либо base64-содержимое `.torrent`-файла (не более 1 МБ). |
| `source_type` | `"magnet" \| "torrent"` | — | Тип источника. |
| `files` | `number[] \| null` | `null` | Индексы файлов для загрузки (null — все файлы торрента; видеофайл обязателен). |

Ответ — карточка [Torrent](../../objects/torrent.md) с полем `files`
(выбранные файлы торрента). Торрент с уже известным `info_hash`
отклоняется (`TORRENT_DUPLICATE`).

Для magnet-ссылок список файлов в момент добавления пуст: сервер запрашивает
метаданные у сети и заполняет файлы асинхронно, после чего владельцу приходит
событие [`[torrents-media]: torrent updated`](../server-to-client/torrents-media.md).

## `[torrents-media]: get library` — список торрентов

```json
{ "direction": "next", "cursor_id": null, "offset": 35 }
```

| Поле | Тип | По умолчанию | Описание |
| --- | --- | --- | --- |
| `direction` | `"prev" \| "next" \| null` | `null` | Направление загрузки (`null` — первая страница, новые сверху). |
| `cursor_id` | `UUIDv7 \| null` | `null` | Id стартовой записи (null — первая страница). |
| `offset` | `number` | `35` | Количество записей (1–100). |

Ответ — массив [Torrent](../../objects/torrent.md) **и** поле
`has_more: boolean` — есть ли продолжение в сторону `direction` (для первой
загрузки — есть ли продолжение после страницы).

## `[torrents-media]: get stream` — URL стрима файла

```json
{ "file_id": "UUIDv7" }
```

Ответ: `{ "url": "…", "format": "progressive" | "hls", "subtitles": true, "subtitles_url": "…", "subtitle_tracks": [ { "index": 0, "label": "Full (eng)", "language": "eng", "url": "…", "path": "Subs/Video.Full.eng.ass", "file_index": 12 } ], "audio_tracks": [ { "index": 0, "title": "Дубляж", "language": "rus", "path": null, "file_index": null }, { "index": 1, "title": "AniFilm (rus)", "language": "rus", "path": "RUS Sound/[AniFilm]/Video.AniFilm.mka", "file_index": 17 } ], "media": { "duration_ms": 8325000, "width": 1920, "height": 1080, "video_codec": "H.264", "audio_codec": "AC3", "audio_channels": 6 }, "progress": { "position_ms": 2535000, "finished": false } | null }` —
ссылка на потоковое чтение файла, формат выдачи, ссылки на субтитры
WebVTT из внешних файлов субтитров торрента (`subtitle_tracks` — по
ссылке на каждую найденную дорожку; `path` и `file_index` — файл субтитров
в торренте; `subtitles_url` — первая дорожка, `null` — дорожек нет; см.
[http/torrents-media.md](../../http/torrents-media.md)), звуковые дорожки
файла (`audio_tracks`: сначала встроенные в контейнер — `path`/`file_index`
равны `null`, затем внешние аудиофайлы торрента — `.mka`, `.flac`, `.ac3`
и т.п. с их `path`/`file_index`; HLS-выдача отдаёт каждую дорожку отдельным
`AUDIO`-рендишеном в master-плейлисте в том же порядке), медиаданные файла
и прогресс просмотра (null — файл ещё не смотрели). Токен в ссылке
короткого срока; при истечении запросите новую.

Если медленная проба файла не успела к ответу, сервер запускает её в фоне и
после завершения присылает событие
[`[torrents-media]: stream updated`](../server-to-client/torrents-media.md)
с уточнёнными `audio_tracks` и `media` (без перезапуска воспроизведения).

## `[torrents-media]: set progress` — прогресс просмотра

```json
{ "file_id": "UUIDv7", "position_ms": 123456, "finished": false }
```

| Поле | Тип | Описание |
| --- | --- | --- |
| `file_id` | `UUIDv7` | Id файла торрента. |
| `position_ms` | `number` | Позиция остановки, мс (≥ 0). |
| `finished` | `boolean` | Просмотрен до конца. |

Ответ — пустой. Резюме хранится на пару пользователь+файл.

## `[torrents-media]: create invite` — создать приглашение-ссылку

```json
{ "torrent_id": "UUIDv7", "name": "Для друзей", "max_users": 0 }
```

*Только владелец.* Приглашение-ссылка на торрент: получивший её пользователь
получает доступ к просмотру (см. `[torrents-media]: subscribe with invite`).

| Поле | Тип | Описание |
| --- | --- | --- |
| `torrent_id` | `UUIDv7` | Id торрента. |
| `name` | `string` | Название приглашения (2–64 символа). |
| `max_users` | `number` | Лимит пользователей по ссылке; `0` — без лимита (0–1000). |

Ответ — объект [Invite](../../objects/invite.md): поле `url` — готовая ссылка
вида `https://<хост>/+<link>`. Ошибки: `NAME_INVALID`,
`MAX_USERS_RANGE_INVALID`, `MAX_USERS_INVALID`, `ACCESS_DENIED`.

## `[torrents-media]: get invites` — список приглашений

```json
{ "torrent_id": "UUIDv7", "direction": null, "cursor_id": null, "offset": 35 }
```

*Только владелец.* `direction` — `"prev" | "next" | null` (null — первая
страница, старые сверху), `offset` — 1–300, `cursor_id` — курсор пагинации.
Ответ — массив [Invite](../../objects/invite.md) **и** поле `has_more: boolean` —
есть ли продолжение в сторону `direction`.

## `[torrents-media]: remove invite` — отозвать приглашение

```json
{ "torrent_id": "UUIDv7", "invite_id": "UUIDv7" }
```

*Только владелец.* Приглашение перестаёт действовать. Ответ — пустой.
Ошибки: `ACCESS_DENIED`, `INVITE_NOT_FOUND` (нет такого приглашения у этого
торрента или оно уже отозвано).

## `[torrents-media]: subscribe with invite` — принять приглашение

```json
{ "invite": "nanoid" }
```

`invite` — значение из ссылки `/+<link>`. Даёт доступ к просмотру торрента,
повторное принятие безопасно.

Ответ: `{ "torrent_id": "UUIDv7" }`.

## `[torrents-media]: set name` — изменить название и id TMDB торрента

```json
{ "torrent_id": "UUIDv7", "name": "Новое название", "tmdb_id": 603 }
```

Ручное имя карточки и/или id фильма в TMDB (например, для корректного
обновления метаданных). Доступно владельцу торрента.

| Поле | Тип | Описание |
| --- | --- | --- |
| `torrent_id` | `UUIDv7` | Id торрента. |
| `name` | `string` | Новое название (до 300 символов, обязательно). |
| `tmdb_id` | `number \| null` | Id фильма TMDB (необязательно): число — сохранить, `null` — очистить, поле отсутствует — не менять. |

Ответ: `{ "torrent_id": "UUIDv7", "name": "Новое название", "tmdb_id": 603 | null }`.

## `[torrents-media]: refresh tmdb` — обновить данные фильма из TMDB

```json
{ "torrent_id": "UUIDv7", "tmdb_id": 603, "name": "Название для поиска" }
```

Обновление метаданных фильма в TMDB: если известен id — фильм запрашивается
напрямую по нему, иначе (или если по id получить не удалось) выполняется
поиск по названию. Доступен владельцу торрента.

| Поле | Тип | Описание |
| --- | --- | --- |
| `torrent_id` | `UUIDv7` | Id торрента. |
| `tmdb_id` | `number \| null` | Id фильма TMDB (необязательно): число — запросить по нему, `null` — не использовать id, поле отсутствует — взять сохранённый id карточки. |
| `name` | `string \| null` | Название для поиска (необязательно; пусто/отсутствует — текущее название карточки). |

Ответ: `{ "tmdb_meta": { … } | null, "poster": { "id": "UUIDv7", "token": "…", "metadata": { … } } | null, "name": "…" | null, "tmdb_id": 603 | null }` —
метаданные фильма, обложка из хранилища, обновлённое название карточки
(локализованное из TMDB) и id фильма TMDB (`null` — не найден/не задан;
`tmdb_meta: null` — ничего не найдено, карточка не меняется). Объект
`poster` и поля `tmdb_meta` (включая `cast[].photo`) — см.
[objects/torrent.md](../../objects/torrent.md).

## `[torrents-media]: remove` — удалить торрент

```json
{ "torrent_id": "UUIDv7" }
```

Ответ: `{ "torrent_id": "UUIDv7" }`. Удаляет торрент целиком: файлы, прогресс
просмотра и шаринг.

## Ошибки

Ошибки валидации возвращаются именованными кодами (`MAGNET_INVALID`,
`TORRENT_FILE_INVALID`, `TORRENT_DUPLICATE`, `VIDEO_FILES_NOT_FOUND`,
`FILE_NOT_READY`, `ACCESS_DENIED`, ...) — см. [errors.md](../errors.md).
