# Errors during search
***
### When searching for a TV Show, it appears and then disappears straight away! Or doesn't appear at all!

This is due to our TV Provider [TVMaze](https://www.tvmaze.com/) not having the metadata we need to process that TV Show. We require TV Maze to supply us with a TVDBId for that show.
You can easily check this by calling the TV Maze API: http://api.tvmaze.com/search/shows?q=Dexter

You can see under the `externals` object there should be a `theTvDb` property. If that is `null` then Ombi cannot process that show.

You can request the `theTvDb` id to be added [here](https://www.tvmaze.com/threads/2677/edit-requests)

***
If you search for a TV show and get this error:

![sorry](https://i.imgur.com/v4NbRjL.jpg)

_This most commonly is caused by incorrect spelling._ 😃

This could also be caused by there not being enough metadata available such as `thetvdbid` and/or episiode information.

These are two checks that Ombi looks for to verify that a show exists and is available to be requested.

Most of the time, you can freely edit the listings on [TVMAZE](https://www.tvmaze.com/) and the [theTVDB](https://www.thetvdb.com/) to have the information needed to make an item available.

If you have edited the TVMAZE and/or theTVDB listings for a show, there is a time delay before the api's have the new information.  Give it a few hours before searching again.
