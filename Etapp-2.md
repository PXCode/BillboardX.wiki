### Projektiplaan
[Projektiplaan](https://github.com/PXCode/BillboardX/wiki/Projektiplaan)

### Testkeskkonna üles seadmine
[Keskkond](http://infoorum.cs.ut.ee/index.php)

### Lühikokkuvõte funktsionaalsusest    
Hetkel töötab Infoorumisse registreerimise süsteem, kus hüperlingile "Registreeru" vajutades avaneb võimalus ennast kasutajaks registreerida. Õnnestunud katse järel peab kasutaja ise liikuma tagasi Infoorumi kodulehele, et sealt ennast äsjaloodud kasutajaga meldida. Meldinud kasutaja saab Infoorumisse ise postitusi postitada. Selleks avaneb eraldi väike aken. Kasutaja saab endaloodud postitusi ka kustutada.

### Esitamisele antud võtted
* **1.1 Andmete salvestamine andmebaasi**
* **1.8 Meldimise (i.k. log in) järel näidatakse lehte, millele kasutaja soovis minna (st. millele viidati)** 
* **1.9 CDN failide test: kui CDN serverile ligipääs puudub kasutatakse kohalikku faili**    
* **2.4 AJAX kasutamine**
<br><i>Meldinud kasutaja saab postitada andmebaasi AJAX-ga, peale postitamist taaslaetakse vastava kategooria(kuhu postitati) sisu(sammuti AJAX-ga).</i>
* **2.9 Autoriseerimine (st. ainult meldinutele kättesaadav funktsionaalsus ja sisu)**
<i> Kasutades php SESSION-t, saab meldinud kasutaja postitada ning OMA postitusi kustutada.</i>  
* **3.5 Rakenduse ülesseadmine testkeskkonda (tähtajaline, 2. etapp)**  
* **3.6 Projektiplaan (tähtajaline, 2. etapp)**
  
