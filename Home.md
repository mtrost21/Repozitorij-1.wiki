# Specifikacija zahtjeva za Softver Help Desk za Centar za informatičku podršku (CIP)

## 1. Uvod 

### 1.1. Svrha

Sadržani SRS (Software requirement specification) dokument je osmišljen da pojasni te prikaže potrebe koje su definirane unutar korisničkih zahtjeva prema kojima će se sastaviti specifikacije za razvitak budućeg programskog rješenja. Specifikacije zahtjeva su namijenjene za interpretaciju i uporabu od strane ciljanih dionika unutar razvitka programskoga rješenja, te kao prikaz planiranog krajnjeg proizvoda kojim se predstavlja slika dovršenog programskoga rješenja prema kupcu od strane programskog inženjera. Ciljani dionici su: Informatičko osoblje koje radi na programsko rješenju (programeri, dizajneri . . . ), Alfa i Beta testeri te kupac programskoga rješenja.

### 1.2. Opseg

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

### 1.3. Definicije, akronimi i skraćenice

**Alfa tester** – osoba koja testira program unutar organizacije/institucije/poduzeća gdje se razvija program i/ili osoba koja je dovedena na ograničeno testiranje unutar te organizacije.
**Beta tester** – osoba koja testira program no nije povezana sa bilo kakvom organizacijom koja radi na projektu koji se testira. Testiranje unutar Beta faze može biti otvorenog (bilo tko) ili zatvorenog (odabrane osobe) tipa.
**SPAM** – *u primjeru help deska – slanje nepotrebnih i bezazlenih zahtjeva u isključivu svrhu smetnje te bezazlenog opterećenje navedene službe.

### 1.4 Reference

830-1998 - IEEE Recommended Practice for Software Requirements Specifications

### 1.5 Struktura dokumenta

## 2. Općeniti opis

### 2.1. Perspektiva proizvoda

Softversko rješenje je osmišljeno kao zamjena za postojeći sustav ( slanje upita u vezi problema preko mailing sustava ili preko usmenog kontakta ). Softversko rješenje je osmišljeno kao web aplikacija preko koje se predaju zahtjevi usmjereni na CIP, te se preko iste web aplikacije prati status obrade zahtjeva zajedno sa direktnim porukama koje su dostavljene na mail adresu korisnika. Softversko rješenje bi trebalo biti nadovezano na foi domene za web stranice te njihove web servere ( nastava.foi, elf.foi, itd. ).  Softversko rješenje bi se prema potrebi držalo kao zasebna web lokacija kojoj se pristupa direktno ili kao referencirana web lokacija na nekim domenama fakulteta. Time bi softversko rješenje ovisilo o FOI web serverima te FOI mailing sustavu. 
Sustav bi zahtijevao resurse za svoje pohranjivanje na FOI serverima koji bi ga održavali kao jednu Foi domenu zajedno sa bazom podataka za arhiviranje zahtjeva, do jednog određenog razdoblja za svrhu arhive. Pošto je softversko rješenje osmišljeno kao web aplikacija, web server bi sadržavao cijelu aplikaciju te podatke dok bi joj korisnici onda pristupali preko njene povezane web domene.


