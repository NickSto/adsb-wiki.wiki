

### Feed adsbexchange with the received traffic

https://github.com/adsbxchange/adsbexchange-978
If you already feed ADS-B/1090, you'll still need this in addition to the normal feed scripts for 1090.

### Separate non-FA display for 978 traffic:

https://github.com/wiedehopf/tar1090#multiple-instances

```
/run/readsb tar1090
/run/skyaware978 978
```

Using this as an instances file should give you /978