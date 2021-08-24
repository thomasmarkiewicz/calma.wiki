# How To

## Add/remove/update a store

Stores are defined here:

https://github.com/thomasmarkiewicz/calma/blob/master/src/data/stores.json

To add or update a store, create a new issue and include text that describes this store in the following JSON format:
```
  {
    "id": "2cc176a02697",
    "name": "Ada's European Market",
    "desc": "",
    "street": "8301 Grand Ave",
    "city": "River Grove",
    "state": "IL",
    "zip": "60171",
    "phone": "",
    "products": ["eggs-medium", "butter", "honey"],
    "lat": 41.9281057,
    "lon": -87.8358121
  }
```
Don't worry about the `id` field if it's a new store but include it if it is an update to existing store.

To get the `lat` and `lon` fields, search for the store in Google maps, zoom in on the location, and right-click on the marker - a menu pops up showing you both the lat and lon.


