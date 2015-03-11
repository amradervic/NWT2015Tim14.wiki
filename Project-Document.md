# Places TO-GO

## Opis sistema

Places TO-GO predstavlja web aplikaciju koja pomaže turistima da pronađu najpopularnija, najbolja mjesta u gradu. 

Aplikacija razlikuje dvije vrste korisnika: neregistrovane i registrovane. Neregistrovanim korisnicima se nudi samo mogućnost pregleda objekata, dok se registrovanim korisnicima aplikacije nude i dodatne mogućnosti kao što su: ocjenjivanje objekata, pisanje recenzije za objekat.

## Zahtjevi i specifikacija aplikacije po modulima

1. System module
   * Tipovi korisnika u aplikaciji su : registrovani i neregistrovani(gost) korisnici.
   * Kod registrovanih korisnika razlikujemo sljedeće dvije privilegije: standardni i administrator.
2. Registration & login module
   * Gost korisnik može odabrati prijavu ili registraciju na sistem.
   * Sistem omogućava registraciju novog korisnika, pri čemu se od korisnika traži da unese: korisničko ime, email i password.
   * Korisnička imena su jedinstvena u sistemu i duga min 4, a max 16 znakova.
   * Korisničke šifre su hashirane kao MD5 hash i duge su minimalno 6 znakova, a max 16.
   * Nakon uspješno obavljene registracije korisnik se može prijaviti na sistem koristeći login podatke.
3. 
