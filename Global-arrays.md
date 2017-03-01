| Array | Description | Img |
| ----- | ----------- | ----------- |
| `Global.availableMedics[0][Medicineid]["diseases"][0]` | This formula returns `id:` of a disease, that's curable by this medicine. Where `Medicineid` is and `id:` of a medicine. | [Imgur](http://i.imgur.com/gtarODN.png)
`Global.refRooms["_object"]["r" + Roomid].patient` | Returns `id` of a patient, that's currently cured in a `"r" + Roomid` room, where `Roomid` is a number (1 - 204). | [Imgur](http://i.imgur.com/n12UAIy.png) |
| `Global.refPatients["_object"]["p" + Patientid]["diseases"]` | This formula returns an array of `id:` s of diseases of this patient, where `Patientid` is an `id:` of this patient. | [Imgur](http://i.imgur.com/xPex6zz.png) |
| `Global.availableRooms[id]` | This formula returns an array of `id` s of rooms, with name, 'id's of diseases that can be cured in this room. | [Imgur](https://i.imgur.com/8T72gtb.png) |
| `Global.availableDiseases[0][id]` | This formula returns an array of `id` s of diseases, with name, time 'id's of room in which it can be cured. | [Imgur](https://i.imgur.com/1M1wHmH.png) |