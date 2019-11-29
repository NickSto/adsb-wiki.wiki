```
sudo systemctl stop piaware
sudo piaware-config feeder-id ""
sudo rm /var/cache/piaware/feeder_id
sudo systemctl restart piaware
```

After a couple of minutes, claim the new site:
https://flightaware.com/adsb/piaware/claim