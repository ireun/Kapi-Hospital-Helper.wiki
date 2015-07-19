| Array | Description | Img |
| ----- | ----------- | ----------- |
| `Global.availableMedics[0][Medicineid]["diseases"][0]` | This formula returns `id:` of a disease, that's curable by this medicine. Where `Medicineid` is and `id:` of a medicine. | [Imgur](http://i.imgur.com/gtarODN.png)
`Global.refRooms["_object"]["r" + Roomid].patient` | Returns `id` of a patient, that's currently cured in a `"r" + Roomid` room, where `Roomid` is a number (1 - 204). | [Imgur](http://i.imgur.com/n12UAIy.png) |
| `Global.refPatients["_object"]["p" + Patientid]["diseases"]` | This formula returns an array of `id:` s of diseases of this patient, where `Patientid` is an `id:` of this patient. | [Imgur](http://i.imgur.com/xPex6zz.png) |