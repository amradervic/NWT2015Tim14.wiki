# Places TO-GO

## Opis sistema

Places TO-GO predstavlja web aplikaciju koja pomaže turistima da pronađu najpopularnija, najbolja mjesta u gradu. 

Aplikacija razlikuje dvije vrste korisnika: neregistrovane i registrovane. Neregistrovanim korisnicima se nudi samo mogućnost pregleda objekata, dok se registrovanim korisnicima aplikacije nude i dodatne mogućnosti kao što su: ocjenjivanje objekata, pisanje recenzije za objekat, te dodavanje novih objekata.

## Zahtjevi i specifikacija aplikacije po modulima

**1. System module**
   * Tipovi korisnika u aplikaciji su : registrovani i neregistrovani (gost) korisnici.
   * Kod registrovanih korisnika razlikujemo sljedeće dvije privilegije: standardni i administrator.

**2. Registration & login module**
   * Gost korisnik može odabrati prijavu ili registraciju na sistem.
   * Sistem omogućava registraciju novog korisnika, pri čemu se od korisnika traži da unese: korisničko ime, email i password.
   * Korisnička imena su jedinstvena u sistemu i duga min 4, a max 16 znakova.
   * Korisničke šifre su hashirane kao MD5 hash i duge su min 6 znakova, a max 16.
   * Nakon uspješno obavljene registracije korisnik se može prijaviti na sistem koristeći login podatke.
   * Ukoliko je korisnik banovan, on se ne može prijaviti na sistem.

**3. User module**
   * Registrovani korisnik ima opciju pregleda svih recenzija koje je on napisao.
   * Registrovanom korisniku se dodjeljuje ocjena sveukupne aktivnosti kao broj recenziranih mjesta.
   * Registrovani korisnik ima mogućnost izmjene emaila i šifre, dok korisničko ime ne može promijeniti.
   * Registrovani korisnik može poslati zahtjev administratoru za dodavanje nove lokacije.
   
**4. Admin module**
   * Administratorski dio sistema je zadužen za dodavanje novih lokacija.
   * Korisnik administrator ima mogućnost pregleda svih korisničkih naloga, kao i banovanje i skidanje bana za korisnika.

**5. Places module**
   * Gost korisnik ima mogućnost čitanja recenzija i pregleda lokacija.
   * Prijavljeni korisnik ima mogućnost pregleda lokacija, čitanja recenzije, kao i pisanje recenzije za objekat.
   * Nakon što korisnik pristupi web aplikaciji i odabere grad, on ima mogućnost odabira podkategorije(npr. zabava, hrana). Odabirom neke podkategorije korisniku se izlistavaju mjesta koja istu nude. Mjesta se izlistavaju po određenom redoslijedu (od najbolje ocijenjenih do najlošije ocijenjenih). 

**6. Search module**
   * Svi korisnici imaju mogućnost pretrage lokacija.

**7. Review module**
   * Prijavljeni korisnik ima mogućnost pisanja recenzije za objekat.
   * Za svaku napisanu recenziju povećava se ocjena sveukupne aktivnosti za korisnika.
   * Za svaku recenziju se pamte podaci o autoru i vremenu objave.
   * Recenzija se unosi u tekstualnom obliku i maksimalna dužina jedne recenzije je ograničena na 10.000 znakova.