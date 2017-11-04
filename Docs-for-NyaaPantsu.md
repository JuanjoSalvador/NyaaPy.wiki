NyaaPantsu (nyaa.pantsu.cat) is another replacement for NyaaTorrents (nyaa.se) since its disappearance few time ago. It provides any public API, so NyaaPy works as API wrapper.

### Pantsu.search(keyword, [category, page, limit, userID, fromID, status, maxage, toDate, fromDate, dateType, minSize, maxSize, sizeType, short, order, lang])

|Parameter|  Type    | |
|---------|----------|-|
|category | String[] | In which categories to search |
|page     | Integer  | Page of the search results |
|limit    | String   | Number of results per page|
|userID   | String   | Uploader ID owning the torrents|
|fromID   | String   | Show results with torrents ID superior to this|
|status   | String   | Torrent status|
|maxage   | String   | Torrents which have been uploaded the last x days|
|toDate   | String   | Torrents which have been uploaded since x `dateType`|
|fromDate | String   | Torrents which have been uploaded the last x `dateType`|
|dateType | String   | Which type of date (`d` for days, `m` for months, `y` for years)|
|minSize  | String   | Filter by minimal size in `sizeType`|
|maxSize  | String   | Filter by maximal size in `sizeType`|
|sizeType | String   | Which type of size (`b` for bytes, `k` for kilobytes, `m` for megabytes, `g` for gigabytes)|
|short    | String   | Torrent sorting type (0 = id, 1 = name, 2 = date, 3 = downloads, 4 = size, 5 = seeders, 6 = leechers, 7 = completed)|
|order    | Boolean  | Order ascending or descending (true = ascending) |
|lang     | String[] | Filter the languages|

Return a JSON object with an array of `Torrent Object`. 

#### Example code

```python
    Pantsu.search('koe no katachi', lang=["es", "ja"], category=[1, 3])
```

See See [NyaaPantsu API docs](https://nyaa.pantsu.cat/apidoc/) for more info.

### Pantsu.view(item_id)

|Parameter|  Type    | |
|---------|----------|-|
|item_id  | Number | Torrent ID |

Return a JSON object (`Torrent Object`). See [NyaaPantsu API docs](https://nyaa.pantsu.cat/apidoc/) for more info.

#### Example code

```python
    Pantsu.view(952801)
```

See See [NyaaPantsu API docs](https://nyaa.pantsu.cat/apidoc/) for more info.

### Pantsu.login(username, password)

Login into NyaaPantsu and returns an `User Object`

|Parameter|  Type    | |
|---------|----------|-|
|username  | String | Username |
|password  | String | Password |

#### Example code

```python
    Pantsu.login('jhon', 'johnspassword')
```

See See [NyaaPantsu API docs](https://nyaa.pantsu.cat/apidoc/) for more info.

### Pantsu.profile(user_id)

Returns the `User Object` for the user with the specified ID

|Parameter|  Type    | |
|---------|----------|-|
| user_id  | Number | User ID |

See See [NyaaPantsu API docs](https://nyaa.pantsu.cat/apidoc/) for more info.
