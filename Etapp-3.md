

1. Paroolid on hashitud/soolatud ja logimine ning registreerimine töötavad.  
2. Verification e-mail registreerimisel ja kasutaja aktiveerimiseks


### Esitamisele antud võtted
* **1.2 Andmebaasi andmete esitamine** 
* **1.3 Agregeeritud andmete esitamine**<br>
_Veebilehe jaluses on näiteks statistika, mis kasutab andmebaasi loodud vaadet(v_statistika), milles kasutatakse omakorda JOIN ja COUNT-i._
* **1.4	Javascriptiga lehe muutmine**
_Postitamise nupule klikkides tegib "pop-up" vorm. Peale postitamist ja ajax-requesti laetakse kogu kategooria, kuhu postitati, sisu uuesti._
* **1.5 Leheosade hilisem laadimine** _jQuery-ga (load() funktsioon). Jalusesse laetakse php failist sisu alles peale ülejäänud lehe laadimist._
* **2.3 Autentimine(Facebook)**  
* **2.5 Veebilehel sisu esitamine kaardil** 
_Kontaktide all on kasutatud google maps API-t_
* **2.7 XML-põhiste keelte kooskasutus (HTML laiendamine teiste keeltega kasutades nimeruume elementide, töötlusjuhiste ja atribuutide eristamiseks)**_keel.xml-s on kaks tag-i nimega "nimi", ühel neist on eesliide k:(namespace) (sellel nodel, on sõne järel tühik). Kontaktide lehel on kasutatud mõlemat tag-i (Demonstreerimaks, et mõlemat tag-i "nimi" on kasutatud, on lehel Nimi kaks korda väljastatud - üks tühikuga, teine ilma)_
* **2.8 Mitmekeelne kasutajaliides**
_keele valik salvestatakse küpsisesse, sõned erinevates keeltes asuvad XML-s_

###Kehtivuse erind
Lubame 1 valideerimise vea, seotud facebook nupu ja onlogin atribuudiga. Tegemist on üldlevinud probleemiga.