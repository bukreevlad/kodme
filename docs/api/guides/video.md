# Видео: библиотека, воспроизведение, плейлисты

Раздел «Видео» объединяет загруженные пользователем видео, трансляции и
плейлисты. События — [videos.md](../websocket/client-to-server/videos.md)
и [video-playlists.md](../websocket/client-to-server/video-playlists.md), объекты —
[Video](../objects/video.md), [VideoPlaylist](../objects/video_playlist.md).
Трансляции: [guide по трансляциям](./broadcasts.md).

## 1. Загрузка видео

Три шага общего [порядка загрузки](./upload.md):

1. `[video]: get upload url` → `{ targets, document_id }`; принимаются
   только видеофайлы, иначе `FILE_KIND_UNSUPPORTED`.
2. Оригинал — `POST`-ом по цели из `targets` (превью, длительность и
   рендеринги качества создаёт сервер).
3. `[video]: save` с `document_id`, `title`, `about`, `is_public` →
   ответ — meta [Video](../objects/video.md), когда файл готов
   к воспроизведению.

Обложка — по тому же шаблону: `[video]: get upload thumb url` → `POST` →
`[video]: save thumb` (или `remove thumb` для снятия).

## 2. Воспроизведение

`file.token` из meta Video читается по адресу хранилища
(см. [HTTP storage](../http/storage.md)):

- `rendition=<метка>` — качество из `file.metadata.renditions`
  (например `360`, `720`, `1080`);
- `size=<ширина>` — превью-картинка;
- без параметров — оригинал.

Длительность, превью и список меток качества — в `file.metadata`
(контракт метадат: [upload.md](./upload.md#метадата)).

## 3. Публичность и доступ

- `is_public: true` — видео/плейлист видно всем в разделе
  (и в полном списке при праве `videos.list_all`).
- `is_public: false` — только владелец; доступ по ссылке-приглашению:
  `[video]: create invite` → объект Invite с `url` → у получателя
  `[invite]: get info` (сведения) и `[video]: subscribe with invite`
  (вход). Ссылки: срок (`expires_at`), лимит (`max_users`), отзыв
  (`remove invite`). Удаление видео отзывает его приглашения.

Права: `videos.create` — загрузка и плейлисты, `videos.manage` —
настройки/удаление своих, `videos.list_all` — полный список раздела.

## 4. Плейлисты

- `[video-playlist]: create` → `[video-playlist]: add item` (повторное добавление
  идемпотентно) — позиция в конец;
- порядок — `[video-playlist]: reorder items`: можно передавать часть списка
  (например, пару при обмене соседних строк);
- содержимое — `[video-playlist]: get items`: строки `{ item_id, position,
  added_at, video }`; массив отдаётся в порядке добавления, очередь
  воспроизведения задаёт поле `position`;
- `items_count` в meta плейлиста считает видео, доступные запрашающему.
