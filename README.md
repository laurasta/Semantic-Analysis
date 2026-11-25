# Semantic-Analysis
x is a Lithuanian review or review excerpt.
y is a list of aspect categories and their corresponding sentiments. One review can contain several aspects with different sentiments. The following examples were manually created to illustrate the task across domains.

| Domain | Input X | Expected output y |
|---|---|---|
| Mobile application | Programėle patogu naudotis, tačiau ji dažnai užstringa. | `USABILITY → positive`, `STABILITY → negative` |
| Smartphone | Kamera fotografuoja ryškiai, bet baterija greitai išsikrauna. | `CAMERA → positive`, `BATTERY → negative` |
| Online shopping | Prekė kokybiška, tačiau pristatymas vėlavo. | `PRODUCT_QUALITY → positive`, `DELIVERY → negative` |
| Restaurant | Maistas buvo skanus, bet padavėjas elgėsi nemandagiai. | `FOOD → positive`, `SERVICE → negative` |
| Subscription | Prenumerata kainuoja 8 eurus per mėnesį. | `PRICE → neutral` |
