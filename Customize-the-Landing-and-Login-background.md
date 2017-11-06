We do have the ability to change what backgrounds are used on the landing and login pages.

This is not done via the Ombi UI, but done in the `appsettings.json` file in the Ombi directory [Example.](https://github.com/tidusjar/Ombi/blob/DotNetCore/src/Ombi/appsettings.json)

If you look at that file you can see the following sections:

```
"LandingPageBackground": {
    "Movies": [
      278,
      244786,
      680,
      155,
      13,
      1891,
      399106
    ],
    "TvShows": [
      121361,
      74205,
      81189,
      79126,
      79349,
      275274
    ]
  }
```

The numbers are TheMovieDbId's for Movies and TvDbId's for Tv Shows.
You are able to add/remove the Id's for the sections to change the background images.
If you do not want any TV shows or Movies then leave that section as an empty array e.g.

```
"LandingPageBackground": {
    "Movies": [
      278,
      244786,
      680,
      155,
      13,
      1891,
      399106
    ],
    "TvShows": []
  }
```

The above we will only show movie backgrounds.