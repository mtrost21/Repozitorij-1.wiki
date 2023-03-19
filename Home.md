# Specifikacija zahtjeva za Softver Help Desk za Centar za informatičku podršku (CIP)

## 1. Uvod 

## 1.1. Svrha

Sadržani SRS (Software requirement specification) dokument je osmišljen da pojasni te prikaže potrebe koje su definirane unutar korisničkih zahtjeva prema kojima će se sastaviti specifikacije za razvitak budućeg programskog rješenja. Specifikacije zahtjeva su namijenjene za interpretaciju i uporabu od strane ciljanih dionika unutar razvitka programskoga rješenja, te kao prikaz planiranog krajnjeg proizvoda kojim se predstavlja slika dovršenog programskoga rješenja prema kupcu od strane programskog inženjera. Ciljani dionici su: Informatičko osoblje koje radi na programsko rješenju (programeri, dizajneri . . . ), Alfa i Beta testeri te kupac programskoga rješenja.

## 1.2. Opseg

Korisnici koji šalju zahtjev djelatnicima Centra su nastavno i nenastavno osoblje na Fakultetu. Do sada su se zahtjevi za pomoć upućivali usmeno ili putem e-maila. Ideja je da postoji softver koji će omogućiti da korisnik pošalje zahtjev djelatnicima Centra pri čemu djelatnici reagiraju na zahtjev ovisno o hitnosti zahtjeva, odnosno, prioritetu. Softver bi trebao omogućiti da se korisnik prijavi u sustav, da korisnik preda zahtjev Centru upisujući opis zahtjeva i navodi sebe kao odgovornu osobu, koja je podnijela zahtjev. Nakon toga djelatnik Centra pregledava zahtjeve, preuzima odgovornost za njihovo rješavanje i dodjeljuje im prioritet. Kako se zahtjev rješava, djelatnik Centra upisuje status zahtjeva te opcionalno upisuje komentare preko kojih se prati što je napravljeno po pitanju zahtjeva. Drugim riječima, „Komentari“ omogućuju praćenje procesa rješavanja problema i upis zadnje promjene koja je napravljena kako bi se problem riješio.
Kategorije prioriteta zahtjeva su prikazane u Tablici 2. Zahtjev može biti visokog prioriteta i na njega treba reagirati unutar 24 sata od prijave. Osim toga, zahtjev može biti srednjeg prioriteta pri čemu na takve zahtjeve treba reagirati unutar 48 sati od prijave. I, posljednje, zahtjev može biti niskog prioriteta pri čemu se takvi zahtjevi mogu rješavati među zadnjima, ali je bitno reagirati na njih unutar 7 dana od prijave.


Stupanj prioriteta | Opis
-- | --
Visok | Zahtjev visokog   prioriteta na koji treba reagirati unutar 24 sata od prijave
Srednji | Zahtjev srednjeg   prioriteta na koji treba reagirati unutar 48 sata od prijave
Nizak | Zahtjev niskog   prioriteta na koji treba reagirati unutar 7 dana od prijave

**Tablica 1 Kategorije prioriteta zahtjeva**


Status zahtjeva (prema Tablici 3) može biti „zaprimljen“ ukoliko je zahtjev tek kreiran, a djelatnik Centra još nije odgovorio na njega, „u postupku“, ako se radi na njegovom rješavanju, „zatvoren“ ako je zahtjev riješen i „odbijen“ ukoliko je djelatnik Centra procijenio da u zahtjevu ne postoji poteškoća koju bi trebalo rješavati. Softver bi trebao omogućiti pregled svih zahtjeva korisnika.


Status zahtjeva | Opis statusa
-- | --
Zaprimljen | Zahtjev je   kreiran od strane korisnika.
U postupku | Djelatnik   Centra je preuzeo zahtjev i on je u postupku rješavanja.
Zatvoren | Zahtjev je   riješen.
odbijen | Zahtjev je   odbijen.

**Tablica 2 Opis statusa zahtjeva**

