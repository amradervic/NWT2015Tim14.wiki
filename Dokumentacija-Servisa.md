# **OBJEKTI**
http://localhost/NWT2015Tim14/index.php/api/objekti - URI
POST http://localhost/NWT2015Tim14/index.php/api/objekti dodavanje novog objekta
potrebni parametri naziv, adresa, grad i tip
GET http://localhost/NWT2015Tim14/index.php/api/objekti prikaz svih objekata
GET http://localhost/NWT2015Tim14/index.php/api/objekti/<id> prikaz objekta sa zadanim id-om
DELETE http://localhost/NWT2015Tim14/index.php/api/objekti/<id> brisanje objekta sa zadanim id-om

***
#**KORISNICI**
http://localhost/NWT2015Tim14/index.php/api/korisnici- URI
POST http://localhost/NWT2015Tim14/index.php/api/korisnici dodavanje novog korisnika
potrebni parametri korisnickoIme, sifra, email, tip, aktivan, banovan
GET http://localhost/NWT2015Tim14/index.php/api/korisnici prikaz svih korisnika
GET http://localhost/NWT2015Tim14/index.php/api/korisnici/<id> prikaz korisnika sa zadanim id-om
DELETE http://localhost/NWT2015Tim14/index.php/api/korisnici/<id> brisanje korisnika sa zadanim id-om

***
#**KATEGORIJE**
http://localhost/NWT2015Tim14/index.php/api/kategorije- URI
POST http://localhost/NWT2015Tim14/index.php/api/kategorije dodavanje nove kategorije
potrebni parametri naziv
GET http://localhost/NWT2015Tim14/index.php/api/kategorije prikaz svih kategorija
GET http://localhost/NWT2015Tim14/index.php/api/kategorije/<id> prikaz kategorije sa zadanim id-om
DELETE http://localhost/NWT2015Tim14/index.php/api/kategorije/<id> brisanje kategorije sa zadanim id-om

***
#**KOMENTARI**
http://localhost/NWT2015Tim14/index.php/api/komentari- URI
POST http://localhost/NWT2015Tim14/index.php/api/komentari dodavanje novog komentara potrebni parametri tekst, vrijemeObjave, Recenzija_idRecenzija, Korisnik_idKorisnik
GET http://localhost/NWT2015Tim14/index.php/api/komentari prikaz svih komentara
GET http://localhost/NWT2015Tim14/index.php/api/komentar/<id> prikaz komentara sa zadanim id-om
DELETE http://localhost/NWT2015Tim14/index.php/api/komentari/<id> brisanje komentara sa zadanim id-om

***
#**LOGIN**
http://localhost/NWT2015Tim14/index.php/api/log- URI
POST http://localhost/NWT2015Tim14/index.php/api/log dodavanje novog logina potrebni parametri ipAdresa, vrijemeLogiranja, Korisnik_idKorisnik
GET http://localhost/NWT2015Tim14/index.php/api/log prikaz svih logiranja
GET http://localhost/NWT2015Tim14/index.php/api/log/<id> prikaz logiranja sa zadanim id-om
DELETE http://localhost/NWT2015Tim14/index.php/api/log/<id> brisanje logiranja sa zadanim id-om

***
#**OBJEKAT_HAS_KATEGORIJA**
http://localhost/NWT2015Tim14/index.php/api/objekat_has_kategorija- URI
POST http://localhost/NWT2015Tim14/index.php/api/objekat_has_kategorija dodavanje nove veze između objekta i kategorije potrebni parametri Objekat_idObjekat, Kategorija_idKategorija
GET http://localhost/NWT2015Tim14/index.php/api/objekat_has_kategorija prikaz svih veza
GET http://localhost/NWT2015Tim14/index.php/api/objekat_has_kategorija/<id> prikaz veza sa zadanim id-om
DELETE http://localhost/NWT2015Tim14/index.php/api/objekat_has_kategorija/<id> brisanje veze sa zadanim id-om

***