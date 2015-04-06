
This section will list all state's url that use in mobile app (Similar like a page url). You can check the code in app.js file

All state's url will prefix with host url like this
>[hostname]/Vocadb/index.html#/[state's url]

For example. This one is for access listing album state
> http://localhost:8383/Vocadb/index.html#/tab/album


#### List all songs 
```sh
tab/song
```

#### Song's detail
- Id : id of song

```sh
tab/song/:Id
```

#### List all artists
```sh
tab/artist
```

#### Artist's detail
- Id : id of artist

```sh
tab/artist/:Id
```

#### List all album
```sh
tab/album
```

#### Album's detail
- Id : id of album

```sh
tab/album/:Id
```

#### List all songs (include PV) 
- Sort by AdditionDate

```sh
tab/recentPV
```

#### List all tag genres

```sh
tab/tag
```

#### List of songs, albums or artists by tag name
- tagName : name of tag

```sh
tab/tag/detail/:tagName
```

#### List all favorite's by user
- currently it's save in web storage by id

```sh
tab/favorites
```

#### About

```sh
tab/about
```
