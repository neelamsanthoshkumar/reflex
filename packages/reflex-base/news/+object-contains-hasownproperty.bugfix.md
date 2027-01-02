Fixed `ObjectVar.contains()` raising a `TypeError` in the browser when the dictionary itself has a `hasOwnProperty` key; the membership check now uses `Object.hasOwn`.
