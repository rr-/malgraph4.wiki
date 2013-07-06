# Roadmap

1. Finish user processor downloads
    1. Download history
    1. Download anime list
    1. Download manga list
1. Make anime/manga processor downloads
    1. Download anime
    1. Download manga
    1. Download relations
    1. Download genres
    1. Download other stuff, including user rating
1. Add database driver
1. Save info from processors to DB
    1. Add table schema
    1. Users
    1. User stuff
    1. Anime/manga
    1. Anime/manga stuff.
1. Add content presenters:  
    There probably should be some `Presenter` abstract class that is implemented by classes like: `UserProfilePresenter`, `GlobalDataPresenter`, ... .  
    Each of these should:
    1. call low-level fast SQL queries,
    1. be able to work in two modes:
        1. dynamic - when you visit user page through your browser,
        1. static - when it's called by back end to cache user data.

# Problems

1. What to do with users that are queued, and then it turns out they do not exist on MAL?
1. What parts should be generated statically, and what dynamically?
1. What about user settings regarding image colours?
1. Front end versus `Presenter`: the front end control flow should probably be done inside abstract methods of `Presenter` (and `UserPresenter`?) class.


# Solved problems
1. Dequeuing users:
    When you visit any user page regardless whether it's cached or not, ready to be served or not - add the user to queue. Back end should pick up users from queue and immediately remove them after processing.
1. Back end control flow:
    1. Pick up queued users,
    1. Download their stuff and put it into DB (`UserProcessor`),
    1. Download missing or old anime/manga stuff and put it into DB (`AnimeProcessor`, `MangaProcessor`),
    1. Render content for all users that were just downloaded (`*Presenter`),
    1. Render global data (`GlobalDataPresenter`).
1. Front end control flow:
    1. Queue users into back end,
    1. If cache exists, send the cache,
    1. If cache does not exist, but user exists in local DB, render and save cache, then send the cache,
    1. Otherwise display friendly message about first-time queue.
1. Back end operating mode - for now, let's assume it should pick up maximally `n` users every run and use control flow described above.