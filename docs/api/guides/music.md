# Музыка: библиотека, воспроизведение, плейлисты

Раздел «Музыка» объединяет загруженные пользователем треки и
музыкальные плейлисты. События — [music.md](../websocket/client-to-server/music.md)
и [music-playlists.md](../websocket/client-to-server/music-playlists.md),
объекты — [Track](../objects/track.md), [MusicPlaylist](../objects/music_playlist.md).

## 1. Загрузка трека

Три шага общего [порядка загрузки](./upload.md):

1. `[music]: get upload url` → `{ targets, document_id }`; принимаются
   только аудиофайлы, иначе `FILE_KIND_UNSUPPORTED`.
2. Оригинал — `POST`-ом по цели из `targets` (теги, обложка и
   осциллограмма создаются на сервере).
3. `[music]: save` с `document_id`, `title`, `artist`, `is_public` →
   ответ — meta [Track](../objects/track.md), когда файл готов
   к воспроизведению.

Если `artist` не передан — сервер возьмёт исполнителя из тегов файла.

## 2. Воспроизведение

`file.token` из meta Track читается по адресу хранилища
(см. [HTTP storage](../http/storage.md)):

- без параметров — оригинал аудио для плеера;
- `size=<ширина>` — превью обложки.

Обложка трека — встроенная картинка альбома: сервер раскладывает её в
`file.metadata.thumbnails`, осциллограмма — в `file.metadata.wave_form`,
теги и длительность — в `file.metadata.tags` и
`file.metadata.original.duration` (контракт метадат:
[upload.md](./upload.md#метадата)).

## 3. Публичность и доступ

- `is_public: true` — трек/плейлист виден всем в разделе
  (и в полном списке при праве `music.list_all`);
- `is_public: false` — только владелец; доступ по ссылке-приглашению:
  `[music]: create invite` → объект Invite с `url` → у получателя
  `[invite]: get info` (сведения) и `[music]: subscribe with invite`
  (вход). Ссылки: срок (`expires_at`), лимит (`max_users`), отзыв
  (`remove invite`). Удаление трека отзывает его приглашения.

Права: `music.create` — загрузка треков и плейлистов, `music.manage` —
настройки/удаление своих, `music.list_all` — полный список раздела.

## 4. Плейлисты

- `[music-playlist]: create` → `[music-playlist]: add item` (повторное добавление
  идемпотентно) — позиция в конец;
- порядок — `[music-playlist]: reorder items`: можно передавать часть списка
  (например, пару при обмене соседних строк);
- содержимое — `[music-playlist]: get items`: строки `{ item_id, track_id,
  position, added_at, track }`; массив отдаётся в порядке добавления, очередь
  воспроизведения задаёт поле `position`;
- `items_count` в meta плейлиста считает треки, доступные запрашающему.

## 5. Страница автора

Список с фильтром `owner_id` (`[music]: get tracks`,
`[music-playlist]: get playlists`) отдаёт **только доступные запрашивающему**
записи автора — публичные, свои и открытые ему по приглашению; чужая
приватность при этом не раскрывается.
