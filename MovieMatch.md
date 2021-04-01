# MovieMatch

https://github.com/LukeChannings/moviematch/

Have you ever spent longer deciding on a movie than it'd take to just watch a random movie? This is an app that helps you and your friends pick a movie to watch from a [Plex](https://www.plex.tv) server.

## How it works

MovieMatch connects to your Plex server and gets a list of movies (from any libraries marked as a movie library).

As many people as you want connect to your MovieMatch server and get a list of shuffled movies. Swipe right to 👍, swipe left to 👎.

If two (or more) people swipe right on the same movie, it'll show up in everyone's matches. The movies that the most people swiped right on will show up first.

## Cloudbox set-up

When running initially, it should ask you to review settings.yml in community

Look for:
```
moviematch:
  subdomain: moviematch
  libraries: Movies
```

`subdomain` Change subdomain to what you would like

`libraries` is a list of libraries to be included in the cards, comma-separated. e.g. Films, or Films,Television, or Films,Workout Videos
