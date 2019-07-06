Includes the following:


* [[Automatic installation for dump1090-fa]]

* Configures fr24feed to work with dump1090-fa

* [[Automatic gain optimization for dump1090-fa]]

* [Retro interface for dump1090-fa](https://github.com/wiedehopf/dump1090-retro-html#dump1090-retro-html)


## Install
```
sudo bash -c "$(wget -q -O - https://raw.githubusercontent.com/wiedehopf/adsb-wiki/master/install-complete.sh)"
hash -r
```
### Configuring location

Use this command specifying latitude, then longitude:

```
dump1090-fa-set-location 50.12344 10.23429
```

**Note:** If you use piaware and have your location configured on flightaware, that location takes precedence!

OR:
<details><summary>expand/collapse</summary>
<p>

You can also configure your location to have the map navigate there automatically when you open the page:

```
sudo nano /etc/default/dump1090-fa
```

Add lat and lon to the decoder options line like in the following example:
```
DECODER_OPTIONS="--lat 50.1 --lon 10.0 --max-range 360"
```

Ctrl-o and enter to save, Ctrl-x to exit

Then restart dump1090-fa to apply the settings:
```
sudo systemctl restart dump1090-fa
```
</p>
</details>



## Uninstall
```
sudo bash -c "$(wget -q -O - https://raw.githubusercontent.com/wiedehopf/adsb-wiki/master/uninstall-complete.sh)"
```

## Two different webinterfaces available:

![retro](https://raw.githubusercontent.com/wiedehopf/adsb-wiki/images/screenshots/dump1090-fa-retro.png)

![SkyView](https://raw.githubusercontent.com/wiedehopf/adsb-wiki/images/screenshots/dump1090-fa.png)