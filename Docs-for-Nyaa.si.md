Nyaa.si is a replacement for NyaaTorrents (nyaa.se) since its disappearance few time ago. It doesn't provide any public API, so I needed to use web scraping methods to make this library.

For this purpose I'm using BeautifulSoup.

### Nyaa.search(keyword, [category, subcategory, filters, page])

Returns a list of dictionarys with the search results.

|Parameter| Type    |     |
|---------|---------|-----|
| keyword | String  | Keyword for the search query |
| category| Integer | See [Categories list](https://github.com/JuanjoSalvador/NyaaPy/wiki/List-of-categories-and-subcategories) |
| subcategory | Integer | See [Categories list](https://github.com/JuanjoSalvador/NyaaPy/wiki/List-of-categories-and-subcategories) |
| filters | Integer | See [Filters list]() |
| page    | Integer | Number between 0 and 1000 |

#### Example code

```python
    Nyaa.search(keyword="Shoukoku no Altair", category=1)
```

Returns a list of dictionaries like this

```python
    'category': "Anime - English-translated",
    'url': "https://nyaa.si/view/968600",
    'name': "[HorribleSubs] Shoukoku no Altair - 14 [720p].mkv",
    'download_url': "https://nyaa.si/download/968600.torrent",
    'magnet': <magnet torrent URI>
    'size': "317.2 MiB",
    'date': "2017-10-13 20:16",
    'seeders': "538",
    'leechers': "286",
    'completed_downloads': "852"
```

### Nyaa.news(number_of_results)

Same as `Nyaa.search()` but takes a number as parameter and returns a list of dictionaries with the first n results of Nyaa.si frontpage. Usually the last uploaded torrents.

|Parameter| Type    |     |
|---------|---------|-----|
| number of results | Integer | Number of results you want to see |

```python
    Nyaa.news(20)
```