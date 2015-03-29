# **OBJEKTI**
http://localhost/NWT2015Tim14/index.php/api/objekti - URI

POST http://localhost/NWT2015Tim14/index.php/api/objekti dodavanje novog objekta
potrebni parametri naziv, adresa, grad i tip

PUT http://localhost/NWT2015Tim14/index.php/api/objekti/<id> update objekta sa zadanim id-om uz navedene parametre koji se žele mijenjati

GET http://localhost/NWT2015Tim14/index.php/api/objekti prikaz svih objekata

GET http://localhost/NWT2015Tim14/index.php/api/objekti/<id> prikaz objekta sa zadanim id-om

DELETE http://localhost/NWT2015Tim14/index.php/api/objekti/<id> brisanje objekta sa zadanim id-om

***
#**KORISNICI**
http://localhost/NWT2015Tim14/index.php/api/korisnici- URI

POST http://localhost/NWT2015Tim14/index.php/api/korisnici dodavanje novog korisnika
potrebni parametri korisnickoIme, sifra, email, tip, aktivan, banovan

PUT http://localhost/NWT2015Tim14/index.php/api/korisnici/<id> update korisnika sa zadanim id-om uz navedene parametre koji se žele mijenjati

GET http://localhost/NWT2015Tim14/index.php/api/korisnici prikaz svih korisnika

GET http://localhost/NWT2015Tim14/index.php/api/korisnici/<id> prikaz korisnika sa zadanim id-om

DELETE http://localhost/NWT2015Tim14/index.php/api/korisnici/<id> brisanje korisnika sa zadanim id-om

***
#**KATEGORIJE**
http://localhost/NWT2015Tim14/index.php/api/kategorije- URI

POST http://localhost/NWT2015Tim14/index.php/api/kategorije dodavanje nove kategorije
potrebni parametri naziv

PUT http://localhost/NWT2015Tim14/index.php/api/kategorije/<id> update kategorije sa zadanim id-om uz navedene parametre koji se žele mijenjati

GET http://localhost/NWT2015Tim14/index.php/api/kategorije prikaz svih kategorija

GET http://localhost/NWT2015Tim14/index.php/api/kategorije/<id> prikaz kategorije sa zadanim id-om

DELETE http://localhost/NWT2015Tim14/index.php/api/kategorije/<id> brisanje kategorije sa zadanim id-om

***
#**KOMENTARI**
http://localhost/NWT2015Tim14/index.php/api/komentari- URI

POST http://localhost/NWT2015Tim14/index.php/api/komentari dodavanje novog komentara potrebni parametri tekst, vrijemeObjave, Recenzija_idRecenzija, Korisnik_idKorisnik

PUT http://localhost/NWT2015Tim14/index.php/api/komentari/<id> update komentara sa zadanim id-om uz navedene parametre koji se žele mijenjati

GET http://localhost/NWT2015Tim14/index.php/api/komentari prikaz svih komentara

GET http://localhost/NWT2015Tim14/index.php/api/komentar/<id> prikaz komentara sa zadanim id-om

DELETE http://localhost/NWT2015Tim14/index.php/api/komentari/<id> brisanje komentara sa zadanim id-om

***
#**LOGIN**
http://localhost/NWT2015Tim14/index.php/api/log- URI

POST http://localhost/NWT2015Tim14/index.php/api/log dodavanje novog logina potrebni parametri ipAdresa, vrijemeLogiranja, Korisnik_idKorisnik

PUT http://localhost/NWT2015Tim14/index.php/api/log/<id> update logina sa zadanim id-om uz navedene parametre koji se žele mijenjati

GET http://localhost/NWT2015Tim14/index.php/api/log prikaz svih logiranja

GET http://localhost/NWT2015Tim14/index.php/api/log/<id> prikaz logiranja sa zadanim id-om

DELETE http://localhost/NWT2015Tim14/index.php/api/log/<id> brisanje logiranja sa zadanim id-om

***
#**OCJENE**
http://localhost/NWT2015Tim14/index.php/api/ocjene- URI

POST http://localhost/NWT2015Tim14/index.php/api/ocjene dodavanje nove ocjene, potrebni parametri vrijednost, Objekat_idObjekat, Korisnik_idKorisnik

PUT http://localhost/NWT2015Tim14/index.php/api/ocjene/<id> update ocjene sa zadanim id-om uz navedene parametre koji se žele mijenjati

GET http://localhost/NWT2015Tim14/index.php/api/ocjene prikaz svih ocjena

GET http://localhost/NWT2015Tim14/index.php/api/ocjene/<id> prikaz ocjene sa zadanim id-om

DELETE http://localhost/NWT2015Tim14/index.php/api/ocjene/<id> brisanje ocjene sa zadanim id-om

***

#**PORUKE**

http://localhost/NWT2015Tim14/index.php/api/privatneporuke- URI

POST http://localhost/NWT2015Tim14/index.php/api/privatneporuke dodavanje nove poruke, potrebni parametri poruka, vrijemeSlanja, naslov, Korisnik_idKorisnik, Korisnik_idKorisnik1

PUT http://localhost/NWT2015Tim14/index.php/api/privatneporuke/<id> update privatne poruke sa zadanim id-om uz navedene parametre koji se žele mijenjati

GET http://localhost/NWT2015Tim14/index.php/api/privatneporuke prikaz svih poruka

GET http://localhost/NWT2015Tim14/index.php/api/privatneporuke/<id> prikaz poruke sa zadanim id-om

DELETE http://localhost/NWT2015Tim14/index.php/api/privatneporuke/<id> brisanje poruke sa zadanim id-om

***
#**RECENZIJE**

http://localhost/NWT2015Tim14/index.php/api/recenzije- URI

POST http://localhost/NWT2015Tim14/index.php/api/recenzije dodavanje nove recenzije, potrebni parametri opis, datumObjave, Objekat_idObjekat, Korisnik_idKorisnik

PUT http://localhost/NWT2015Tim14/index.php/api/recenzije/<id> update recenzije sa zadanim id-om uz navedene parametre koji se žele mijenjati

GET http://localhost/NWT2015Tim14/index.php/api/recenzije prikaz svih recenzija

GET http://localhost/NWT2015Tim14/index.php/api/recenzije/<id> prikaz recenzije sa zadanim id-om

DELETE http://localhost/NWT2015Tim14/index.php/api/recenzije/<id> brisanje recenzije sa zadanim id-om

***
