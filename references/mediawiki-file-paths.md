# MediaWiki File Path Hashing on Wikimedia Commons

Wikimedia Commons stores uploaded files in a directory structure determined by the MD5 hash of the **original filename** (with spaces replaced by underscores).

## Hashing Algorithm

1. Start with the original filename as it appears on Commons
2. Replace all spaces with underscores (`_`)
3. Compute the MD5 hash of this string using UTF-8 encoding
4. Use the first character and first two characters of the MD5 hash to form the directory path

## Path Structure

```
upload.wikimedia.org/wikipedia/commons/{hash[0]}/{hash[0:2]}/{filename}
```

Where:
- `hash[0]` = first character of MD5 hex digest
- `hash[0:2]` = first two characters of MD5 hex digest
- `filename` = the filename with underscores (exactly as used for hashing)

## Example

Filename on Commons: `Mozart - Le Nozze di Figaro (Fricsay) - Act 3 - 53. Che soave zeffiretto.ogg`

Step 1: Replace spaces with underscores
```
Mozart_-_Le_Nozze_di_Figaro_(Fricsay)_-_Act_3_-_53._Che_soave_zeffiretto.ogg
```

Step 2: Compute MD5 (UTF-8)
```
MD5("Mozart_-_Le_Nozze_di_Figaro_(Fricsay)_-_Act_3_-_53._Che_soave_zeffiretto.ogg") = d862141abeb780319150947bd8668219
```

Step 3: Build path
```
d/d8
```

Step 4: Full URLs

**OGG original:**
```
https://upload.wikimedia.org/wikipedia/commons/d/d8/Mozart_-_Le_Nozze_di_Figaro_(Fricsay)_-_Act_3_-_53._Che_soave_zeffiretto.ogg
```

**MP3 transcode:**
```
https://upload.wikimedia.org/wikipedia/commons/transcoded/d/d8/Mozart_-_Le_Nozze_di_Figaro_(Fricsay)_-_Act_3_-_53._Che_soave_zeffiretto.ogg/Mozart_-_Le_Nozze_di_Figaro_(Fricsay)_-_Act_3_-_53._Che_soave_zeffiretto.ogg.mp3
```

## Python Implementation

```python
import hashlib

filename = "Mozart - Le Nozze di Figaro (Fricsay) - Act 3 - 53. Che soave zeffiretto.ogg"
filename_with_underscores = filename.replace(" ", "_")
md5 = hashlib.md5(filename_with_underscores.encode("utf-8")).hexdigest()
path = f"{md5[0]}/{md5[0:2]}"
print(path)  # Output: d/d8
```

## Important Notes

- The hash is computed from the **original filename with underscores**, NOT the URL-encoded version
- Parentheses, periods, hyphens, and other special characters are preserved in the filename string
- The `transcoded/` prefix is used for automatically generated derivative formats (MP3, WebM, etc.)
- Transcoded files are placed in the same hash directory structure under `transcoded/`
- MP3 transcode filenames append `.mp3` to the original OGG filename: `filename.ogg` -> `filename.ogg.mp3`
