# Torrent — торрент

Торрент в коллекции пользователя (вкладка «Торренты» раздела «Видео»).
События — [torrents-media.md](../websocket/client-to-server/torrents-media.md).

```json
{
  "id": "UUIDv7",
  "owner_id": "UUIDv7",
  "name": "Big.Buck.Bunny.720p",
  "info_hash": "b63eaa9720ee797667ef58ea35ef7d81ab5d1c16",
  "total_size": 332243668,
  "status": "ready",
  "poster_file": null,
  "poster_document_id": "UUIDv7",
  "tmdb_id": 603,
  "poster": {
    "id": "UUIDv7",
    "token": "<JWT: download-file>",
    "metadata": {
      "thumbnails": [{ "width": 400, "size": 12345 }, { "width": 800, "size": 34567 }],
      "placeholder": "data:image/webp;base64,…"
    }
  },
  "tmdb_meta": {
    "tmdb_id": 603,
    "title": "…",
    "original_title": "…",
    "year": "1999",
    "release_date": "1999-03-31",
    "vote_average": 8.2,
    "vote_count": 25000,
    "genres": ["фантастика"],
    "overview": "…",
    "tagline": "…",
    "runtime_minutes": 136,
    "certification": "16+",
    "countries": ["США"],
    "languages": ["русский", "английский"],
    "companies": ["Warner Bros."],
    "directors": ["…"],
    "writers": ["…"],
    "composers": ["…"],
    "cast": [{
      "id": 6384,
      "name": "…",
      "character": "…",
      "profile_url": "…",
      "photo_document_id": "UUIDv7",
      "photo": {
        "id": "UUIDv7",
        "token": "<JWT: download-file>",
        "metadata": { "thumbnails": [{ "width": 400, "size": 12345 }], "placeholder": "data:image/webp;base64,…" }
      }
    }],
    "imdb_id": "tt0133093",
    "poster_url": "…",
    "backdrop_url": "…"
  },
  "files_count": 2,
  "created_at": "2026-12-30T14:00:00.000Z",
  "updated_at": "2026-12-30T14:10:00.000Z"
}
```

| Поле | Тип | Описание |
| --- | --- | --- |
| `id` | `UUIDv7` | Id торрента. |
| `owner_id` | `UUIDv7` | Id владельца (добавил торрент). |
| `name` | `string` | Имя торрента; после получения метаданных TMDB заменяется локализованным названием фильма (`tmdb_meta.title`, запасное — `original_title`). |
| `info_hash` | `string` | Хеш раздачи (hex, 40 символов). |
| `total_size` | `number` | Суммарный размер файлов, байт. |
| `status` | `string` | `queued` — файлы определяются, `ready` — готов к просмотру, `error` — ошибка. |
| `poster_file` | `string \| null` | Устаревшее поле постера (оставлено для совместимости; обложка теперь в `poster`). |
| `poster_document_id` | `UUIDv7 \| null` | Id документа обложки в хранилище. |
| `tmdb_id` | `number \| null` | Id фильма в TMDB (может задаваться вручную в форме редактирования и обновляется при получении метаданных); используется при обновлении метаданных фильма и предзаполняет форму редактирования. `null` — не задан. |
| `poster` | `object \| null` | Обложка из хранилища: `id`, `token`, `metadata` (`thumbnails` — ширины превью `400`/`800`/`1200`, `placeholder` — LQIP). Может быть `null`, если обложка ещё не создана; запасной вариант — `tmdb_meta.poster_url`. Скачивание — `GET /api/v1/storage/<poster.id>?size=<ширина>&token=<poster.token>` (без `size` — оригинал). |
| `tmdb_meta` | `object \| null` | Метаданные фильма из TMDB: `tmdb_id`, `title`, `original_title`, `year`, `release_date`, `vote_average`, `vote_count`, `genres`, `overview`, `tagline`, `runtime_minutes`, `certification`, `countries`, `languages`, `companies`, `directors`, `writers`, `composers`, `cast` (`id`, `name`, `character`, `profile_url`, `photo_document_id`, `photo` — объект вида `poster`), `imdb_id`, `poster_url`, `backdrop_url`. Часть полей может отсутствовать у карточек, обновлённых до расширения метаданных; `poster_url` и `profile_url` остаются запасными ссылками на CDN TMDB. `null` — не запрашивались или не найдены; заполняются, если в конфиге сервера указан `tmdb_token`. |
| `files_count` | `number` | Количество файлов торрента. |
| `created_at` | `ISO 8601` | Дата добавления. |
| `updated_at` | `ISO 8601` | Дата изменения. |

## Файлы торрента

`[torrents-media]: add torrent` возвращает файлы торрента:

```json
{ "file_index": 0, "path": "Content/big_buck_bunny_720p.mp4", "size": 59000000, "is_video": true }
```

| Поле | Тип | Описание |
| --- | --- | --- |
| `file_index` | `number` | Индекс файла в торренте. |
| `path` | `string` | Путь файла внутри торрента. |
| `size` | `number` | Размер файла, байт. |
| `is_video` | `boolean` | Является ли файл видеофайлом. |

Для magnet-ссылок список файлов уточняется после загрузки метаданных.

Список торрентов (`get library`) возвращает у каждой карточки поле `files` —
массив всех файлов торрента (видео, аудио, субтитры, шрифты и т.п.) с полями
`id` (id файла; используется для стрима видеофайлов), `file_index`, `path`,
`size`, `is_video`, `duration_ms` и `video_meta` (длительность и кодеки;
заполняются после первого чтения видеофайла).
