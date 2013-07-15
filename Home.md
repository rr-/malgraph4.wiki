# Roadmap

1. Add layout.
1. Add static controllers and views.
1. Add user controllers and views.
1. Add local config.

# Problems

1. What to do with users that are queued, and then it turns out they do not exist on MAL?  
    Do quick ajax request?
1. What parts should be generated statically, and what dynamically?
1. What about user settings regarding image colours?


# Solved problems
1. Dequeuing users:
    When you visit any user page regardless whether it's cached or not, ready to be served or not - add the user to queue. Back end should pick up users from queue and immediately remove them after processing.
1. Back end control flow:
    1. Pick up queued users,
    1. Download their stuff and put it into DB (`UserProcessor`),
    1. Download missing or old anime/manga stuff and put it into DB (`AnimeProcessor`, `MangaProcessor`),
    1. Render content for all users that were just downloaded (`*Controller`),
    1. Render global data (`GlobalDataPresenter`).
1. Front end control flow:
    1. Queue users into back end,
    1. If cache exists:
        1. Send the cache
    1. Otherwise:
        1. If user exists in local DB:
            1. render and save cache, then send the cache,
        1. Otherwise:
            1. Display friendly message that user does not exists and he was put in the processing queue.
1. Back end operating mode - for now, let's assume it should pick up maximally `n` users every run and use control flow described above.