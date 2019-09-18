Searching for a Match
------

Actually you can find out what encoding suit the best three different way.

```python
#import as usual
from charset_normalizer import CharsetNormalizerMatches as CnM

#first way, most commonly used. using bytes.
CnM.from_bytes(
    '我没有埋怨，磋砣的只是一些时间。'.encode('gb18030')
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

These methods take three optionals arguments as below : 

  - `steps`; default 10 --> Number of steps or block to extract from target 
  - `chunk_size`; default 512 --> Size of each block in byte
  - `threshold`; default 0.2 (or 20 %)  --> Maximum amount of chaos tolerated on first pass

```python
#import as usual
from charset_normalizer import CharsetNormalizerMatches as CnM

#first way, most commonly used. using bytes.
CnM.from_bytes(
    '我没有埋怨，磋砣的只是一些时间。'.encode('gb18030'),
    steps=10,  # tweak those settings according to your needs
    chunk_size=512,
    threshold=0.2
)
```