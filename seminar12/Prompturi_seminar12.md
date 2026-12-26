# Seminar 12 – prompturi pentru lucrul live în Claude

Toate prompturile se rulează în aceeași conversație din Claude, cu folderul proiectului deschis. De la Prompt 2, designul se face în Claude Design (în caseta de mesaj: Output > Design).

Fiecare prompt are două variante: gata completată pentru CarteLiberă și generică, cu paranteze drepte de completat.

## Descrierea temei (CarteLiberă)

CarteLiberă este o platformă web prin care studenții ASE își dau și primesc manuale folosite, gratuit sau la preț mic. Studentul pune cartea „pe raft”, cu starea ei și locul de predare; ceilalți caută după materie și facultate și o rezervă. Utilizatori: studenți de 19–24 de ani, majoritatea de pe telefon, între cursuri. Personalitate: prietenoasă, ordonată, studențească.

## Prompt 1 – pregătim folderul

Se rulează în aplicația Claude, cu folderul proiectului deschis. AGENTS.md conține regulile de lucru, providerul de componente (shadcn/ui) și regula mobil întâi. Regulile anti-AI intră în DESIGN.md la Prompt 3.

### Varianta CarteLiberă

```
Lucrăm la licența mea în folderul deschis. Pregătește-l:

1. AGENTS.md, cu:
   - descrierea proiectului de mai jos;
   - regulile de lucru: citește DESIGN.md înainte de orice ecran; scrie
     întâi un plan scurt; după, verifică rezultatul față de DESIGN.md
     și de secțiunea lui „Ce evităm” și corectează ce nu se potrivește;
   - componente: shadcn/ui, temate cu culorile și fonturile din DESIGN.md;
   - fiecare ecran are două versiuni: mobil (390 px), proiectată prima,
     și desktop (1280 px);
   - logourile merg în logo/, ecranele în ecrane/; textele sunt în română.
2. DESIGN.md gol și ECRANE.md cu ecranele:
   pagina principală, rezultatele căutării, pagina unei cărți,
   pune un anunț, rezervările mele, panoul de superadmin, pagina de debug.
3. Folderele referinte/, logo/ și ecrane/.

Descrierea proiectului: CarteLiberă este o platformă web prin care studenții ASE își dau și primesc manuale folosite, gratuit sau la preț mic. Studentul pune cartea „pe raft”, cu starea ei și locul de predare; ceilalți caută după materie și facultate și o rezervă. Utilizatori: studenți de 19–24 de ani, majoritatea de pe telefon, între cursuri. Personalitate: prietenoasă, ordonată, studențească.
```

### Varianta generică

```
Lucrăm la licența mea în folderul deschis. Pregătește-l:

1. AGENTS.md, cu:
   - descrierea proiectului de mai jos;
   - regulile de lucru: citește DESIGN.md înainte de orice ecran; scrie
     întâi un plan scurt; după, verifică rezultatul față de DESIGN.md
     și de secțiunea lui „Ce evităm” și corectează ce nu se potrivește;
   - componente: shadcn/ui, temate cu culorile și fonturile din DESIGN.md;
   - fiecare ecran are două versiuni: mobil (390 px), proiectată prima,
     și desktop (1280 px);
   - logourile merg în logo/, ecranele în ecrane/; textele sunt în română.
2. DESIGN.md gol și ECRANE.md cu ecranele:
   [ecranele pentru utilizator], panoul de superadmin, pagina de debug.
3. Folderele referinte/, logo/ și ecrane/.

Descrierea proiectului: [Nume] este [ce face, în 1–2 propoziții]. Utilizatori: [cine], majoritatea de pe [telefon / laptop]. Personalitate: [cuvânt 1], [cuvânt 2], [cuvânt 3].
```

## Prompt 2 – patru direcții în Claude Design

Tot în conversația de la Prompt 1: în caseta de mesaj, Output > Design. Cele 4 direcții apar pe același canvas. Studenții pot lăsa comentarii direct pe elemente.

### Varianta CarteLiberă

```
[În aceeași conversație: Output > Design.]

Proiectul: CarteLiberă – platformă prin care studenții ASE își dau și primesc
manuale folosite; majoritatea intră de pe telefon, între cursuri.
Personalitate: prietenoasă, ordonată, studențească.
Ce ne place:
- Vinted: anunțuri cu poză mare, preț vizibil și puțin text;
- Goodreads: pagina unei cărți pune coperta și autorul în centru;
- Cărturești: aerul cultural de librărie.

Propune 4 direcții de design complete, A, B, C și D, pe același canvas.
Fiecare are:
- un nume și ideea ei într-o propoziție;
- 5–6 culori (nume, hex, rol), două fonturi Google Fonts și scala;
- colțuri, spațiere, umbre sau lipsa lor;
- logoul (simbol și nume), plus simbolul singur la 24 px;
- primul ecran al paginii principale, pe desktop și pe telefon;
- 3 butoane și un mesaj de eroare, în tonul ei.

Cele 4 diferă pe mai multe axe deodată: culoarea principală, tipul fontului
(serif, sans, grotesc), densitatea, formele. Nu 4 nuanțe ale aceleiași idei.
Gândește întâi cele 4 planuri și refă-l pe cel care ar merge pe orice aplicație.
Evită: gradient mov-albastru, fundal crem cu accent teracotă, emoji, Inter.
```

### Varianta generică

```
[În aceeași conversație: Output > Design.]

Proiectul: [Nume] – [ce face, într-o propoziție]; majoritatea intră de pe
[telefon / laptop]. Personalitate: [cuvânt 1], [cuvânt 2], [cuvânt 3].
Ce ne place:
- [site 1]: [ce anume ne place];
- [site 2]: [ce anume ne place];
- [site 3]: [ce anume ne place].

Propune 4 direcții de design complete, A, B, C și D, pe același canvas.
Fiecare are:
- un nume și ideea ei într-o propoziție;
- 5–6 culori (nume, hex, rol), două fonturi Google Fonts și scala;
- colțuri, spațiere, umbre sau lipsa lor;
- logoul (simbol și nume), plus simbolul singur la 24 px;
- primul ecran al paginii principale, pe desktop și pe telefon;
- 3 butoane și un mesaj de eroare, în tonul ei.

Cele 4 diferă pe mai multe axe deodată: culoarea principală, tipul fontului
(serif, sans, grotesc), densitatea, formele. Nu 4 nuanțe ale aceleiași idei.
Gândește întâi cele 4 planuri și refă-l pe cel care ar merge pe orice aplicație.
Evită: gradient mov-albastru, fundal crem cu accent teracotă, emoji, Inter.
```

## Prompt 3 – alegem și facem design system-ul

DESIGN.md și SVG-ul logoului se pun în folderul proiectului (logo/). De acolo le citește orice agent, nu doar Claude Design.

### Varianta CarteLiberă

```
Aleg direcția [A / B / C / D].
[Opțional: iau de la direcția [X] [fontul de titluri / culoarea de accent].]
[Opțional: aplică și comentariile lăsate pe canvas.]

1. Fă din ea design system-ul CarteLiberă: culori, fonturi cu scala, spațiere,
   colțuri, componentele de bază (butoane, câmpuri, carduri, meniu)
   și logoul pe fundal deschis și pe fundal închis.
2. Dă-mi tot design language-ul ca fișier DESIGN.md, cu secțiunile:
   Personalitate, Culori, Tipografie, Spațiere și forme, Componente,
   Logo, Tonul textelor, Ce evităm. Și logoul ca SVG.
3. În „Ce evităm” trece și: gradient mov-albastru, fundal crem cu accent
   teracotă, un cuvânt colorat în titlu, etichete cu MAJUSCULE, carduri
   identice cu iconițe în cercuri, cifre inventate, „→” pe butoane, emoji,
   texte de marketing, animații la fiecare secțiune.
```

### Varianta generică

```
Aleg direcția [A / B / C / D].
[Opțional: iau de la direcția [X] [fontul de titluri / culoarea de accent].]
[Opțional: aplică și comentariile lăsate pe canvas.]

1. Fă din ea design system-ul [nume]: culori, fonturi cu scala, spațiere,
   colțuri, componentele de bază (butoane, câmpuri, carduri, meniu)
   și logoul pe fundal deschis și pe fundal închis.
2. Dă-mi tot design language-ul ca fișier DESIGN.md, cu secțiunile:
   Personalitate, Culori, Tipografie, Spațiere și forme, Componente,
   Logo, Tonul textelor, Ce evităm. Și logoul ca SVG.
3. În „Ce evităm” trece și: gradient mov-albastru, fundal crem cu accent
   teracotă, un cuvânt colorat în titlu, etichete cu MAJUSCULE, carduri
   identice cu iconițe în cercuri, cifre inventate, „→” pe butoane, emoji,
   texte de marketing, animații la fiecare secțiune.
```

## Prompt 4 – pagina de debug

Se face înaintea ecranelor: dacă ceva nu e consecvent, se vede aici, nu pe 7 ecrane deodată.

### Varianta CarteLiberă

```
Folosind design system-ul CarteLiberă, fă pagina de debug: o pagină internă
cu toate elementele interfeței, ca să vedem dacă totul e consecvent.

- fonturile, cu toată scala de mărimi și greutățile;
- culorile, cu numele, hex-ul și contrastul textului pe fiecare;
- toate componentele (shadcn/ui, temate după design system), fiecare în
  toate stările: normal, hover, focus, dezactivat, eroare, încărcare, gol;
- toate animațiile, fiecare cu un buton care o pornește din nou;
- iconurile, spațierile și colțurile;
- logoul în toate variantele.

Pagina e în română și arată bine și pe telefon.
```

### Varianta generică

```
Folosind design system-ul [nume], fă pagina de debug: o pagină internă
cu toate elementele interfeței, ca să vedem dacă totul e consecvent.

- fonturile, cu toată scala de mărimi și greutățile;
- culorile, cu numele, hex-ul și contrastul textului pe fiecare;
- toate componentele (shadcn/ui, temate după design system), fiecare în
  toate stările: normal, hover, focus, dezactivat, eroare, încărcare, gol;
- toate animațiile, fiecare cu un buton care o pornește din nou;
- iconurile, spațierile și colțurile;
- logoul în toate variantele.

Pagina e în română și arată bine și pe telefon.
```

## Prompt 5 – ecranele pentru student

Arată planul înainte de construcție și verificarea de la final.

### Varianta CarteLiberă

```
Folosind design system-ul CarteLiberă și componentele shadcn/ui,
fă ecranele pentru student, fiecare în două versiuni separate:
mobil (390 px), proiectată prima, și desktop (1280 px).

1. pagina principală: căutare după materie și facultate, „Puse azi pe raft”;
2. rezultatele căutării, cu filtre: facultate, preț, starea cărții;
3. pagina unei cărți: coperta, starea, prețul, locul de predare, Rezervă cartea;
4. pune un anunț: formularul, cu validări și mesaje de eroare;
5. rezervările mele: ce am rezervat eu și ce mi-au rezervat alții.

Pe mobil nu micșorezi desktopul: alt meniu, butoane mari, filtrele într-un panou.
Conținut realist, în română, fără cifre inventate.
Înainte să construiești, scrie-mi planul: cum se leagă ecranele între ele.
După, verifică fiecare ecran față de design system și „Ce evităm” și corectează.
```

### Varianta generică

```
Folosind design system-ul [nume] și componentele shadcn/ui,
fă ecranele pentru utilizator, fiecare în două versiuni separate:
mobil (390 px), proiectată prima, și desktop (1280 px).

1. [ecranul 1]: [ce conține];
2. [ecranul 2]: [ce conține];
3. [ecranul 3]: [ce conține];
4. [ecranul 4]: [ce conține].

Pe mobil nu micșorezi desktopul: alt meniu, butoane mari, filtrele într-un panou.
Conținut realist, în română, fără cifre inventate.
Înainte să construiești, scrie-mi planul: cum se leagă ecranele între ele.
După, verifică fiecare ecran față de design system și „Ce evităm” și corectează.
```

## Prompt 6 – panoul de superadmin

Ecran de lucru, nu de prezentare: mai dens, tabele, filtre, acțiuni. Căutările fără rezultat sunt informație utilă pentru proprietar.

### Varianta CarteLiberă

```
Fă panoul de superadmin pentru CarteLiberă, unde vedem tot ce se întâmplă:

- azi: anunțuri noi, rezervări, cărți predate, utilizatori noi;
- anunțurile raportate, de verificat, cu acțiunile Aprobă și Ascunde;
- activitatea recentă: cine a pus, a rezervat sau a predat o carte;
- căutările fără rezultat: ce manuale caută studenții și nu găsesc;
- tabelul cu utilizatorii, cu căutare și filtre (Data Table din shadcn/ui).

Cifre realiste pentru o platformă studențească la început: zeci, nu mii.
Același design system, dar mai dens: e un ecran de lucru, nu de prezentare.
Versiunea principală e pe desktop; pe mobil, doar indicatorii de azi și raportările.
```

### Varianta generică

```
Fă panoul de superadmin pentru [nume], unde vedem tot ce se întâmplă:

- azi: [ce numărăm zilnic: 3–4 indicatori];
- [ce trebuie verificat sau aprobat], cu acțiunile [Aprobă] și [Respinge];
- activitatea recentă: [ce acțiuni ale utilizatorilor urmărim];
- [ce căutăm să înțelegem din date];
- tabelul cu utilizatorii, cu căutare și filtre (Data Table din shadcn/ui).

Cifre realiste pentru stadiul aplicației, nu inventate.
Același design system, dar mai dens: e un ecran de lucru, nu de prezentare.
Versiunea principală e pe desktop; pe mobil, doar [ce trebuie văzut urgent].
```

## Prompt 7 – trei variante pentru o secțiune

Aceeași regulă ca la direcții: variantele pornesc de la idei diferite.

### Varianta CarteLiberă

```
Fă 3 variante diferite pentru secțiunea „Puse azi pe raft”, pe canvas,
una lângă alta, fiecare pe desktop și pe telefon:
A – anunțurile ca un raft de cărți, cu cotoarele la vedere;
B – o listă densă, ușor de scanat, ca un catalog de bibliotecă;
C – ce crezi tu că merge cel mai bine pentru utilizatorii noștri pe telefon.

Toate respectă design system-ul. Sub fiecare variantă, o propoziție:
pentru ce fel de utilizator e cea mai bună.
```

### Varianta generică

```
Fă 3 variante diferite pentru secțiunea [secțiunea], pe canvas,
una lângă alta, fiecare pe desktop și pe telefon:
A – [prima idee];
B – [a doua idee];
C – ce crezi tu că merge cel mai bine pentru utilizatorii noștri pe telefon.

Toate respectă design system-ul. Sub fiecare variantă, o propoziție:
pentru ce fel de utilizator e cea mai bună.
```

## Prompt 8 – aplicăm varianta, cu modificări precise

Studenții spun ce nu le place; tu transformi „nu arată bine” într-o cerință cu valori concrete.

### Varianta CarteLiberă

```
Aplică pe pagina principală varianta [A / B / C] pentru „Puse azi pe raft”,
cu modificările:
- prețul „Gratuit” e evidențiat cu culoarea de accent;
  prețurile în lei rămân text normal;
- distanța dintre anunțuri este de 24 px;
- pe telefon, anunțurile apar câte unul pe rând.

Restul ecranelor rămâne exact cum este.
```

### Varianta generică

```
Aplică pe pagina principală varianta [A / B / C] pentru [secțiunea],
cu modificările:
- [ce se schimbă, cu valori concrete,
  de exemplu „distanța dintre elemente: 24 px”];
- [a doua modificare];
- pe telefon, [cum trebuie să arate].

Restul ecranelor rămâne exact cum este.
```

## Prompt 9 – un ecran nou, doar din DESIGN.md

Tot în aceeași conversație. Demonstrația: promptul nu spune nimic despre design, agentul recitește DESIGN.md și ecranul iese din aceeași familie, chiar dacă detaliile de la începutul conversației s-au pierdut.

### Varianta CarteLiberă

```
Recitește AGENTS.md și DESIGN.md din folder.
Fă ecranul „Profilul meu”, pe mobil și pe desktop, în ecrane/profil.html.
Studentul își vede datele, facultatea și anunțurile puse și le poate edita.

Nu îți spun nimic despre culori sau fonturi: le iei din DESIGN.md.
La final, spune-mi ce reguli din DESIGN.md ai aplicat și ce ai verificat.
```

### Varianta generică

```
Recitește AGENTS.md și DESIGN.md din folder.
Fă ecranul „[nume ecran]”, pe mobil și pe desktop, în ecrane/[fișier].html.
Pe acest ecran, utilizatorul [ce face acolo, într-o propoziție].

Nu îți spun nimic despre culori sau fonturi: le iei din DESIGN.md.
La final, spune-mi ce reguli din DESIGN.md ai aplicat și ce ai verificat.
```

## Prompt 10 – verificarea anti-AI

Regulile de bază sunt deja în DESIGN.md; aici adăugăm tiparele mai fine, inclusiv shadcn/ui lăsat pe tema implicită.

### Varianta CarteLiberă

```
Verifică toate ecranele, pe mobil și pe desktop, plus superadminul și debugul,
după secțiunea „Ce evităm” din DESIGN.md și după regulile de mai jos.
Fă-mi întâi o listă cu tot ce le încalcă, cu ecranul și locul exact,
apoi corectează.

- un singur font sau fonturile implicite (Inter, Roboto, Arial);
- shadcn/ui lăsat pe tema implicită, nepersonalizat;
- toate secțiunile la fel, aceeași grilă de carduri repetată;
- texte centrate peste tot; numerotare 01 / 02 / 03 unde nu sunt pași;
- butoane care nu spun ce se întâmplă („Trimite”, „Află mai multe”);
- erori care se scuză în loc să spună ce faci.
```

### Varianta generică

```
Verifică toate ecranele [aplicației], pe mobil și pe desktop,
după secțiunea „Ce evităm” din DESIGN.md și după regulile de mai jos.
Fă-mi întâi o listă cu tot ce le încalcă, cu ecranul și locul exact,
apoi corectează.

- un singur font sau fonturile implicite (Inter, Roboto, Arial);
- shadcn/ui lăsat pe tema implicită, nepersonalizat;
- toate secțiunile la fel, aceeași grilă de carduri repetată;
- texte centrate peste tot; numerotare 01 / 02 / 03 unde nu sunt pași;
- butoane care nu spun ce se întâmplă („Trimite”, „Află mai multe”);
- erori care se scuză în loc să spună ce faci.
```

## Pentru comparație: promptul slab

```
Fă-mi un site pentru licența mea.
```
