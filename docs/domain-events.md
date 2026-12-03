<!-- Карта событий, команд и чтений (Event Storming) -->

# Карта событий (Event Storming)

## Команды (Commands) -> События (Events)

### Контекст: Catalog

* `PublishTitle` -> 🟢 **`TitlePublished`** (Содержит: `TitleId`, `Metadata`)
* `AddSeason` -> 🟢 **`SeasonAdded`** (Содержит: `SeasonId`, `TitleId`, `SeasonNumber`)
* `ReleaseEpisode` -> 🟢 **`EpisodeReleased`** (Содержит: `EpisodeId`, `SeasonId`, `EpisodeNumber`)

### Контекст: Playback

* `RecordProgress` -> 🟢 **`ProgressUpdated`** (Содержит: `UserId`, `EpisodeId`, `Timestamp`, `Duration`)
* `MarkCompleted` -> 🟢 **`EpisodeCompleted`** (Содержит: `UserId`, `EpisodeId`, `CompletedAt`)

### Контекст: User

* `AddToWatchlist` -> 🟢 **`TitleAddedToWatchlist`** (Содержит: `UserId`, `TitleId`, `Status`)
* `ChangeWatchStatus` -> 🟢 **`WatchStatusChanged`** (Содержит: `UserId`, `TitleId`, `OldStatus`, `NewStatus`)

## Чтения (Queries / Reads)

Это операции, которые не меняют состояние домена. Они собирают данные из разных контекстов для отображения.

* **`GetContinueWatching`** (Playback + Catalog): Возвращает список эпизодов, на которых пользователь остановился, обогащенный названиями и постерами.
* **`GetWatchHistory`** (Playback + Catalog): Хронология просмотров.
* **`SearchCatalog`** (Catalog): Поиск тайтлов по фильтрам (жанр, год, статус релиза).
