# 1. Projektni plan

Kao model izrade aplikacije odabran je vodopadni model. Vodopadni model razvoja je najstariji sustavni pristup  razvoju softvera, a smatra se da je nastao u 60-tim godinama 20. stoljeća kao posljedica tada uobičajenog hardverskog  pristupa razvoju gdje su kasnije promjene u razvoju skupe. Vodopadni model se zasniva na slijednom odvijanju faza razvoja što znači da sljedeća faza može početi tek kada prethodna završi, s tim da se vraćanje na prethodnu fazu izbjegava. Ovakav model razvoja je primijenjen velikim projektima gdje su zahtjevi detaljno definirani, i gdje se ne  očekuju izmjene. Također je primijenjiv prilikom izrade novih sustava kada razvojni tim ima malo iskustva, a problematika je koncepcijski dobro objašnjena. S obzirom da je ovo naše prvo iskustvo u izradi aplikacije vodopadni model je korišten radi svoje jednostavnosti.

Faze vodopadnog modela:
1. Planiranje projekta
1. Analiza zahtjeva
1. Dizajn arhitekture
1. Implementacija
1. Testiranje
1. Isporuka

Referenca: _Sommerville, I., Software Engineering, 8th ed., Pearson Education, 2007._    
Petra Banić

## 1.1. Projektni tim
Timski rad smatra se kao najbolji način organizacije rada, a ujedno je i najčešće korišteni oblik organizacije u praksi. Iz tog razloga i na našem projektnom zadatku izrade aplikacije, rad se izvodi u timu.
Naš tim se sastoji od 3 člana:
Ime i prezime | E-mail adresa (FOI) | JMBAG      | Github korisničko ime
------------  | ------------------- | ---------- | ---------------------
Marija Arki   | marki@foi.hr        | 0016130365 | mararki
Petra Banić   | pbanic@foi.hr       | 0016131752 | pbanic
Erik Baukovac | ebaukovac@foi.hr    | 0016133052 | ErikBaukovac

Marija Arki
## 1.2. Terminski plan projekta
Terminski plan projekta je izrađen u alatu Microsoft Project 2019 i sadrži okviran plan trajanja svake faze.
<a href="https://github.com/foivz/r20-marki-pbanic-ebaukovac/blob/master/Documentation/Vremenik.png"><img src="https://github.com/foivz/r20-marki-pbanic-ebaukovac/blob/master/Documentation/Vremenik.png"></a>
<a href="https://github.com/foivz/r20-marki-pbanic-ebaukovac/blob/master/Dijagrami/Gant.PNG"><img src="https://github.com/foivz/r20-marki-pbanic-ebaukovac/blob/master/Dijagrami/Gant.PNG"></a>

Član | Workload (u satima)| 
------ | ----- | 
Marija Arki | 100 |
Petra Banić | 150 |
Erik Baukovac | 220 |
 
Erik Baukovac
## 1.3. Zaduženja članova tima
Svaki član tima ima specifične zadatke i uloge koje su opisane u sljedećoj tablici:
Oznaka | Naziv | Kratki opis | Odgovorni član tima
------ | ----- | ----------- | -------------------
F00 | Upravljanje tvrtkama | Omogućiti prodaju aplikacije različitim tvrtkama od koje svaka ima jednu ili više apoteka u svom vlasništu. Svakoj tvrtci se kreira po jedan master administrativni račun kojim se provode dolje popisane funkcionalnosti. | Arki
F0A | Administriranje | Master administrator kreira vlastite apoteke te upravlja ostalim podacima te tvrtke (npr. podacima zaposlenika). | Arki
F01    | Registracija i prijava | Aplikacija ima tri uloge Administratora (Registracija novih zaposlenika, unos, ažuriranje i brisanje lijekova u sustavu, kreiranje opcija loyalty programa kupaca), Zaposlenik (Pristup pregledu podataka i ažuriranju stanja, kreiranje i storniranje računa i kreiranje loyalty kartice kupca) i Korisnika (Rezervacija lijekova, online registracija pomoću loyalty kartice).  | Banić
F02    | Unos, ažuriranje i brisanje podataka o lijekovima  | Administrator ima ovlasti unosa podataka o lijekovima koji su dostopni za kupnju te njihovo ažuriranje i brisanje. Zaposlenici imaju pravo pregleda i ažuriranja podataka lijekova (automatsko smanjenje količine).  | Baukovac
F03    |  Unos, ažuriranje i brisanje podataka o zaposlenicima i dobavljačima | Administrator je ovlašten za unos, ažuriranje i brisanje podataka o zaposlenicima i dobavljačima. Zaposlenici bi isključivo bili u mogućnosti vidjeti osnovne podatke o dobavljačima (naziv, adresa, telefonski broj, OIB), dok pristup podacima o zaposlenicima ne bi bili u mogućnosti vidjeti.  | Baukovac
F04    | Kreiranje, izdavanje, pregled i storniranje računa  | Svaki zaposlenik koji ima pristup sustavu može kreirati, izdavati, stonirati i pregledati račune . Kod prodaje lijekova potrebno je uzeti u obzir loyalty pogodnosti. Računi se ne brišu jer svi podaci o njima trebaju biti evidentirani u sustavu. | Arki
F05     | Izrada loyalty kartice | Zaposlenik ima mogućnost izrade loyalty kartice odnosno unos, pregledavanje i ažuriranje podataka o kupcima. | Banić
F06    | Izrada članskih opcija  | Administrator ima mogućnosti izrade, ažuriranja i brisanja članskih opcija koje se koriste kod izrade loyalty kartice. | Banić
F07    | Rezervacija lijekova  | Korisnik ima mogućnost prijave u sustav, ako je prije toga izradio loyalty kartice. Korisnik ima mogućnost rezervirati lijek online koji kasnije može fizički preuzeti. Ako lijek nije dostupan, sustav će korisniku automatski poslati mail čim lijek postane dostupan. | Baukovac
F08    | Nabava lijekova  | Zaposlenici su zaduženi za izradu narudžbenice, a potom i primke na temelju otpremnice dobivene od dobavljača te se ona izrađuje prilikom zaprimanja novog lijeka kako bi podaci bili vidljivi u sustavu. Ako lijek ne postoji u sustavu, zaposlenik unosi podatke o njemu. | Baukovac
F09 | Izvješća | Izraditi izvješća s tabličnim i graf prikazima o kupcima (loyalty karticama), prometu, lijekovima i slično. Izvješća je potrebno spremiti u PDF i omogućiti ispis. | Arki
F10 | Obavijest | Aplikacija automatski šalje e-mail podsjetnike klijentima o svim rezervacijama lijekova koji su stigli toga dana. Potrebno implementirati kao windows servis koji admin apoteke može upaliti ili ugasiti. | Banić
F11 | Analiza | Sustav svako jutro automatski šalje mail sa popisom lijekova kojih će nestati na zalihama u sljedećih N dana (7 <= N <= 30, podesivo u sustavu). Izračun se temelji na projekciji buduće prodaje temeljem podataka o prodaji u prethodnih M dana (30 <= M <= 90, podesivo u sustavu). | Baukovac

Petra Banić
## 1.4. Proračun i budžet projekta
U nastavku slijedi popis cijena usluga izrade aplikacije za koje smatramo da su prikladne na temelju našeg poslovnog sastanka. Budžet projekta iznosi **114.671,25 HRK**, do čega smo došli na temelju popisa svih aktivnosti potrebnih za realizaciju projekta.
<a href="https://github.com/foivz/r20-marki-pbanic-ebaukovac/blob/master/Documentation/Troškovnik.jpg"><img src="https://github.com/foivz/r20-marki-pbanic-ebaukovac/blob/master/Documentation/Troškovnik.jpg"></a>       
Marija Arki

## 1.5. Ponuda naručitelju
Ponudu smo izradili na temelju dogovorenih usluga koje su nužne kako bi ispunili korisničke zahtjeve i uspješno izradili aplikaciju. Na kraju ovog dokumenta nalazi se cjenik koji uključuje sljedeće usluge: izrada plana projekta, izrada dokumentacije, modeliranje te uslugu izrade aplikacije. Navedeni dokument možete pronaći ovdje: [[https://github.com/foivz/r20-marki-pbanic-ebaukovac/blob/master/Documentation/Ponuda.pdf]]     
Petra Banić






