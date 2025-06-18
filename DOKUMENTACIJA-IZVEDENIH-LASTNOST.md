## Funkcionalnosti
---
### Prijava in registracija

- ***Namen implementacije:***  Omogočiti varen dostop do sistema in omogočiti ustvarjanje osebnega računa, s katerima uporabniki lahko dostopajo do drugih funkcionalnostih aplikacije

- ***Način implementacije:*** Obrazec za login in register na frontend delu aplikacije pošlje podatke na POST /api/user/register ali /api/user/login in nato vrne JWT token, ki je potem shranjen v lokalnem pomnilniku brkalnika. Če gre za registracijo, podatki so še shranjeni v podatkovni bazi. S pomočjo Google OAuth uporabniki lahko tudi uporabljajo Google-ov obrazec da pošiljajo podatke za avtentikacijo in prejmejo JWT žetone.

- ***Način uporabe:*** Uporabnik v ustrezenih obrazcih vnaša podatke za prijavo ali registracijo, in ga potem po pošiljanju podatkov, aplikacija shrani podatke za avtentikacijo v brskalnikov pomnilnik in uporabnika preusmeri na ustrezeno stran.

### Avtorizacija in zaščita route-ov

- ***Namen implementacije:*** V aplikaciji imamo akcije, do katerih uporabniki ne morejo dostopati brez prijave ali brez administracijskih pravic, tako da je te akcije potrebno ustrezno zaščititi.

- ***Način implementacije:*** Na backendu pri usmerjevalniku uiporabljamo 2 middleware-ja. En preverja če je zahtevku podan veljaven token za avtentikacijo, drugi pa preverja če uporabnik, ki pošilja zahtrevo ima administratorske pravice, se pravi če ima 'admin' vlogo v podatkovni bazi.

- ***Način uporabe:*** Ko uporabnik poskuša dostopati do določene akcije, do katere nima dostopa, aplikacija pravočasno prepreči izvajanje te akcije in preusmeri uporabnika na ustrezeno stran.


### Prikaz na zemljevidu

- ***Namen implementacije:***

- ***Način implementacije:***

- ***Način uporabe:***

### Dodajanje prijav

- ***Namen implementacije:***

- ***Način implementacije:***

- ***Način uporabe:***

### Filtracija točk na zemljevidu

- ***Namen implementacije:***

- ***Način implementacije:***

- ***Način uporabe:***

### Iskanje poti do najbližje točke

- ***Namen implementacije:***

- ***Način implementacije:***

- ***Način uporabe:***

### Zbiranje točk in pridobivanje nagrad

- ***Namen implementacije:***

- ***Način implementacije:***

- ***Način uporabe:***

### Napredovanje statusa nagrad

- ***Namen implementacije:***

- ***Način implementacije:***

- ***Način uporabe:***