Using path "/usr/local/bin/lessc" on mac OSX will throw this error.

The quick fix:

1) `sudo nano /usr/local/bin/koala-lessc`

2) write:
```
#!/bin/sh
/usr/local/bin/node /usr/local/bin/lessc $@
```

3) `sudo chmod +x /usr/local/bin/koala-lessc`

4) use `/usr/local/bin/koala-lessc` as compiler path in Koala