Welcome to the anime-anthology-ui wiki!

How to use anilist api:

Anilist API uses GraphQL. If you want to try out a query, go here: https://anilist.co/graphiql

For example, try this:
```
{
  Media(id: 15125, type:ANIME) {
    id
    coverImage
    bannerImage
  }
}
```

We're able to freely issue queries like this to display data in this app. Try typing things and if it autocompletes, it exists.