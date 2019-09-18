Welcome to the charset_normalizer wiki!
-------

This library aim to *assist you in finding what encoding suit the best to content*.
It **DOES NOT** try to uncover the originating encoding, in fact this program does not care about it. 

By originating we means the one that was precisly used to encode a text file.

Precisly 

```python
my_byte_str = 'Bonjour, je suis à la recherche d\'une aide sur les étoiles'.encode('cp1252')
```

We ARE NOT looking for **cp1252** BUT FOR **Bonjour, je suis à la recherche d'une aide sur les étoiles**.

Because of this : 
```python
my_byte_str.decode('cp1252') == my_byte_str.decode('cp1256') == my_byte_str.decode('cp1258') == my_byte_str.decode('iso8859_14')
# Print True !
```

