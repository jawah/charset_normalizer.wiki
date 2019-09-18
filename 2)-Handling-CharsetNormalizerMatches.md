Handling CharsetNormalizerMatches
-----------

Using `from_bytes`, `from_fp` or `from_path` should return a **CharsetNormalizerMatches** object.

This object behave like a **list**.

A **CharsetNormalizerMatches** object contain from zero to many **CharsetNormalizerMatch** object.

## 🚀 Basic Usage

Mostly you will want to get straight to the best match.

```python
from charset_normalizer.normalizer import CharsetNormalizerMatches as CnM

my_byte_str = 'Bonjour, je suis à la recherche d\'une aide sur les étoiles'.encode('cp1252')

results = CnM.from_bytes(my_byte_str)

print('We have {} result(s)'.format(len(results)))

# Going to best result immediatly
print(
    results.best().first()
)

# Iterate on best results
for el in results.best():
    print(el)
```

From a **CharsetNormalizerMatches** object, those methods are availables : 

  - `best()` Single match or list of matches
  - `first()` Extract the first match available in object

This property is available : 

  - `could_be_from_charset` Return a list of encoding that fit content


