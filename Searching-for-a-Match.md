Searching for a Match
------

Actually you can find out what encoding suit the best three different way.

```python
#import as usual
from charset_normalizer import CharsetNormalizerMatches as CnM

#first way, most commonly used. using bytes.
CnM.from_bytes(
    '我没有埋怨，磋砣的只是一些时间。'.encode('gb18030'),
)

#second way, using a path
CnM.from_path(
    './data/sample.1.ar.srt'
)

#at least, you can use fp or any BytesIO-like class.
with open('./data/sample.1.ar.srt', 'rb') as fp:
    CnM.from_fp(fp)
```



Each static method **from_bytes**, **from_path** and **from_fp** : 

  - return a *CharsetNormalizerMatches* object


