# Jõudlustestid

Jõudlustestid viisime läbi keskkonnas loadimpact.com

## Kokkuvõte
Test kestis 5 minutit ja tipphetkel oli korraga 50 aktiivset virtuaal kasutajat. Sel hetkel tuli virtuaal kasutaja laadimise ajaks 1.36 sekundit. Suurim laadimise aeg 1.71 sekundit oli 22 aktiivse kasutajaga. Graafikus esinebminimaalne laadimisaeg 817 ms 42 kasutajaga.

Keskmiseks laadimisajaks tuli 1.18s. Maksimaalne aeg oli 11.56s ja minimaalne 716.8 ms. Loendati 277 külastust. Päringuid kokku tehti 2231.

![VU arvu ja kiiruse suhe](https://github.com/PXCode/BillboardX/blob/master/testid/j%C3%B5udlustestid/StressTest1.PNG)

![Kokkuvõttev info](https://github.com/PXCode/BillboardX/blob/master/testid/j%C3%B5udlustestid/StressTest3.PNG)

##Täpsemalt
js.cdn laadimiseks kulus keskmiselt 126.66ms.
fb.ja skripti laadimiseks keskmiselt 124.57 ms.
jquery-ui.min.js laadimiseks keskmiselt 378.6 ms.
Stiililehe style.css laadimiseks 258.92 ms.
Index.php laadimiseks 451.62 ms.
Ikooni laadimiseks 245.11 ms.
script.js laadimiseks keskmiselt 129.56 ms.

![Detailne laadimiskiiruste tabel](https://github.com/PXCode/BillboardX/blob/master/testid/j%C3%B5udlustestid/StressTest2.PNG)

[Link detailsele raportile.](https://github.com/PXCode/BillboardX/blob/master/testid/j%C3%B5udlustestid/raport.csv)