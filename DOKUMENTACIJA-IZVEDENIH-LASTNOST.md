## Funkcionalnosti

### Prijava in registracija

- ***Namen implementacije:***  Omogočiti varen dostop do sistema in omogočiti ustvarjanje osebnega računa, s katerima uporabniki lahko dostopajo do drugih funkcionalnostih aplikacije

- ***Način implementacije:*** Obrazec za login in register na frontend delu aplikacije pošlje podatke na POST /api/user/register ali /api/user/login in nato vrne JWT token, ki je potem shranjen v lokalnem pomnilniku brkalnika. Če gre za registracijo, podatki so še shranjeni v podatkovni bazi. S pomočjo Google OAuth uporabniki lahko tudi uporabljajo Google-ov obrazec da pošiljajo podatke za avtentikacijo in prejmejo JWT žetone.

- ***Način uporabe:*** Uporabnik v ustrezenih obrazcih vnaša podatke za prijavo ali registracijo, in ga potem po pošiljanju podatkov, aplikacija shrani podatke za avtentikacijo v brskalnikov pomnilnik in uporabnika preusmeri na ustrezeno stran.

### Avtorizacija in zaščita route-ov

- ***Namen implementacije:*** V aplikaciji imamo akcije, do katerih uporabniki ne morejo dostopati brez prijave ali brez administracijskih pravic, tako da je te akcije potrebno ustrezno zaščititi.

- ***Način implementacije:*** Na backendu pri usmerjevalniku uiporabljamo 2 middleware-ja. En preverja če je zahtevku podan veljaven token za avtentikacijo, drugi pa preverja če uporabnik, ki pošilja zahtrevo ima administratorske pravice, se pravi če ima 'admin' vlogo v podatkovni bazi.

- ***Način uporabe:*** Ko uporabnik poskuša dostopati do določene akcije, do katere nima dostopa, aplikacija pravočasno prepreči izvajanje te akcije in preusmeri uporabnika na ustrezeno stran.


### Prikaz na zemljevidu

- ***Namen implementacije:*** Uporabniku je potrebno omogočiti interaktiven prikaz zemljevida, kjer lahko vidi lokacije prijav in lokacije mest za odlaganje odpadkov

- ***Način implementacije:*** Na frontendu je uporabljen Leaflet JS knjižnica za prikaz interaktivnega zemljevida. Lokacije točk kot so POI-ji (smetnjaki, zbirališča in eko-otoki) in prijav so pridobljene iz baze preko GET zahtevkov na /api/poi in /api/report in so potem ustrezeno prikazani na zemljevidu.

- ***Način uporabe:*** Uporabnik na zemljevidu lahko vidi vse točke, ki so imajo ustrezeno oblikovanje in lahko klikne na eno od njih da vidi podrobne podatke o posamezni točki.

### Dodajanje prijav

- ***Namen implementacije:*** Uporabniku je potrebno omogočiti da doda novo prijavo.

- ***Način implementacije:*** Podatki o novi prijavi, ki so vnešeni v obrazec se posredujejo in podajo v POST zahtevko na /api/report, in se nato nova prijava vnaša v bazo.

- ***Način uporabe:*** Uporabnik na zemljevid izbere lokacijo in odpre obrazec, kjer poda podatke kot so naslov, opis, slika in tip prijave. Nato klikne na gumb za pošiljanje in aplikacija obela logiko za vnašanje prijav v bazo.

### Filtracija točk na zemljevidu

- ***Namen implementacije:*** Uporabnikov prikaz je lahko preveč zapleten če so prikazane čisto vse točke. Potrebno je uporabniku omogočiti da vidi le točke, ki ga zanimajo.

- ***Način implementacije:*** Filtracija točk na zemljevidu deluje prek stanja activeLayer, ki določa, kateri tip točk (smetnjaki, reciklažni otoki, odlagališča ali prijave) se prikažejo. Ko uporabnik s klikom na gumb spremeni filter, se posodobi activeLayer in zemljevid ponovno upodobi samo ustrezne točke. Iskanje poti do najbližje točke prav tako upošteva aktiven filter, da najde ustrezno destinacijo.

- ***Način uporabe:*** Uporabnik nad zemljevidom ima gumbe, katere lahko klikne da izbere tipe točk, ki želi da bodo prikazane na zemljevidu.

### Iskanje poti do najbližje točke

- ***Namen implementacije:*** Uporabnik lahko vidi veliko število mest za odlaganje odpadkov, vendar ga zanima, katera je najbližja njegovi trenutni lokaciji. Moramo omogočiti da uporabnik lahko vidi katera točka gre za najbližje mesto in kako naj uporabnik pride do tja.

- ***Način implementacije:*** Iskanje in risanje poti deluje v treh korakih: Za določitev lokacije uporabnika, aplikacija s pomočjo navigator.geolocation pridobi trenutne koordinate. Glede na aktiven filter (activeLayer), aplikacija poišče najbližjo točko (POI ali prijavo) z izračunom razdalje (Haversinova formula). Za risanje poti, je uporabljen OSRM API, da dobi optimalno peš pot med uporabnikom in ciljno točko ter jo prikaže kot modro črto (Polyline) na zemljevidu.

- ***Način uporabe:*** Uporabnik na zemljevid klikne gumb za iskanje najbližje poti, in mu je potem na zemljevidu izrisana pot do najbližje točke.

### Napredovanje statusa nagrad

- ***Namen implementacije:*** Ko uporabniki pošljejo prijavo, želimo omogočiti uporabnikom in komunalnim podjetjem da spremljajo prijavo, ter ustrezno posodobljajo status prijave, ali brišejo neveljavne prijave.

- ***Način implementacije:*** Ko administrator napreduje prijavo, se pošilja PATCH zahtevka na /api/report/:id/status, kjer se v telo zahtevke poda novi status, ali se pa pošilja DELETE /api/report/:id če hoče izbrisati neveljavno prijavo. 

- ***Način uporabe:*** Administrator na admin dashboardu, v seznamu izbere prijavo, katero hoče posodobiti. Tam ima izbiro da prijavo izbriše, ali pa napreduje njen status. Statusi grejo iz "reported" v "in_progress" in na koncu v "cleaned", če je težava razrešena.

### Zbiranje točk in pridobivanje nagrad

- ***Namen implementacije:*** Potrebno je motivirati uporabnike da pošiljajo veljavne prijave. Zato je potrebno implentirati kakšen sistem nagrad za uspešne prijave.

- ***Način implementacije:*** Ko je status prijave spremenjen v "cleaned", logika v backendu poskrbi da uporabnik prejme 200 točk. Preverja se, katere nagrade uporabnik še ni pridobil in ali ima dovolj točk zanje. Če izpolni pogoje, sistem naključno izbere eno od možnih nagrad in dodeli uporabniku. Poleg same nagrade se shrani tudi informacija o partnerju (npr. podjetju, ki nagrado ponuja) in natančni vrsti nagrade (npr. popust ali darilni bon). Uporabnikove točke se zmanjšajo za ceno nagrade. Postopek se ponavlja, dokler uporabnik ne zbere vseh 6 nagrad. Ko doseže ta cilj, se označi kot zaključeno sezono in ne more več prejemati novih nagrad, čeprav še vedno lahko zbira točke za prihodnje sezone.

- ***Način uporabe:*** Uporabnik lahko na stran profila, kjer lahko vidi svoje točke in nagrade. Za vsako prijavo, ki je uspešno obdelana do konca, pridobi 200 točk. Pridobljene nagrade lahko vidi kot značke. Sezona traja od oktobra do naslednjega oktobra in tekom sezon lahko zbere 6 nagrad. Če je zbral vseh 6 nagrad, je sezone zanj konec.
