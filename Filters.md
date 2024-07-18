Nyaa filters allow us to remove unwanted results from the searching, removing untrusted or remakes torrents.

The filters are basically three:

```
0 - No filter (default)
1 - No remakes
2 - Trusted only
```

If you need to use them, just pass the `filters` keyword. You can only pass one filter per request.

```python
from nyaapy.nyaasi.nyaa import Nyaa

# Search for `Kimi No Na Wa` at Nyaa with "Trusted only" filter
Nyaa.search(keyword="kimi no na wa", filters=2)
```