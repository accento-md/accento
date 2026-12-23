# Context pentru Claude: site-ul „Accento”

Copiază tot textul de mai jos într-un chat nou cu Claude și atașează arhiva Accento_site.zip
(sau fișierul index.html și folderul img). Apoi scrie ce vrei să schimbi.

---

Lucrez la site-ul magazinului meu „Accento”, un catalog de bijuterii, ceasuri, accesorii și
cadouri pentru casă, în limba română, cu prețuri în lei. Ți-am atașat site-ul: index.html și folderul img/.
Te rog să păstrezi designul și funcțiile existente și să modifici doar ce îți cer.

## Cum e construit
- Totul e într-un singur fișier, index.html (HTML, CSS și JavaScript simplu), iar pozele sunt în img/.
- Produsele sunt în lista `const P = [...]`. Fiecare produs are câmpurile:
  - id: numele fișierului de poză (img/ID.jpg)
  - n: nume
  - c: categorie (bijuterii, ceasuri, accesorii sau casa)
  - pr: preț
  - t: etichete (el, ea, casa)
  - d: descriere
  - x: lista de detalii
  - opțional v: variante {n, pr?, img?, d?}; vl: eticheta variantelor; g: poze suplimentare
- Când variantele au prețuri diferite, cardul arată „de la X lei”. La clic pe o variantă se schimbă poza, prețul și descrierea.
- Coșul se salvează în localStorage sub cheia 'accento-cos'. Nu există login și nici conturi.
  Comanda se face printr-un formular (nume, telefon, adresă, observații) și se afișează un rezumat cu butonul „Copiază comanda”.
- Gift Box Builder (secțiunea #gift-box, cheia 'accento-gb'). Clientul alege produse și primește reducere:
  - 2 produse: 50–80 lei
  - 3–4 produse: 100–130 lei
  - 5 sau mai multe: 130–300 lei
  - Prețul final se rotunjește „frumos” (terminații 99, 49, 9, apoi 0 sau 5).
- Pagina Acasă (hero): textul în stânga, 6 videouri în dreapta (detalii mai jos) și o bandă cu produse care derulează.
- Mod întunecat: butonul lună/soare, iar alegerea se salvează în 'accento-mode'. Implicit urmează setarea telefonului.
- Culori: fundal #FAF6F0, carduri #F2ECE3, text #232623, butoane #17462E. Titlurile sunt cu font serif.
- Contact: telefon +37360563990, Instagram accento.md (cu cod QR în img/qr-instagram.svg), email accento.md@gmail.com.

- Perechi cu preț de set (PAIRS): ceas minimalist alb + negru = 999 lei, în coș și în Gift Box.
  În Gift Box perechea are preț fix și nu intră în reducerea de cutie.
- Variantele pot avea `old` (preț tăiat + „Economisești”), iar produsul poate avea `nt` (notă sub butonul de cumpărare).

- Catalog: pe telefon 2 coloane; la început apar 16 produse (PAGE0), apoi câte 20 (PAGE) cu „Arată mai multe”.
  La „Recomandate”, primele sunt produsele din lista FEAT (selecție manuală; pe viitor: produse populare din comenzi).
  Meniul „Sortare” are și „Buget”: Sub 499 / 699 / 999 / 1499 lei (PRICES, include prețul limită). Butonul rapid „Sub 499 lei” e în rândul de filtre.
  Bara de filtre rămâne fixată sus la derulare; pe telefon filtrele sunt pe un rând glisabil.
- Pagina Acasă: 6 videouri (img/hero-1…6.mp4, poster img/hero-poster.jpg) rulează pe rând cu crossfade.

- Link direct la produs: …/accento/#id-produs deschide fereastra produsului (la deschidere adresa primește #id, la închidere se curăță).
  În fereastră: „Distribuie” pe telefon (meniul de partajare), „Copiază linkul” pe calculator. În previzualizare se folosește SITE_URL.
- Fereastra produsului are „Poate îți place și”: 4 produse din aceeași categorie, același public (el/ea), preț apropiat.
- Secțiunea „Livrare și plată” (#livrare, link în meniu): Chișinău 1–2 zile (curier sau ridicare), restul țării 1–2 zile rutieră / 3–4 zile poștă,
  plata numerar la primire. LIVRARE: gratuită de la 599 lei; sub 599 lei 20–40 lei în Chișinău, 40–70 lei în afara Chișinăului.
  Coșul arată „Mai adaugă X lei pentru livrare gratuită”; comanda primește rândul „Livrare: …”. Același rezumat apare sub „Livrare” în formularul de comandă.
- Buton flotant „Scrie-ne” (dreapta jos) deschide un mic meniu: Instagram (https://ig.me/m/accento.md) și Messenger (https://m.me/1505859535949987).
- Cadou la comandă (PROMO): de la 799 lei pix elegant + 2 rezerve, de la 1199 lei pix negru + notebook + rezervă.
  Coșul arată cât mai trebuie adăugat (bară de progres); cadoul apare ca rând în comandă (Sheets/Telegram). PROMO = [] sau PROMO_PANA o oprește.
  Promoția durează până se termină cadourile (în limita stocului); Ana-Maria anunță când se oprește.
- Etichete pe carduri: „Set” automat (produse cu variantă „Set…”), „Nou” pentru lista NOU până la NOU_PANA (2027-01-31).
- Previzualizarea linkului (og:image): img/og-accento.jpg, 1200×630, titlul „Accento – cadouri și accesorii”.

## Reguli
- Mărcile producătorilor de ceasuri (Casio, Pagani Design, Poedagar, Dearno, Benyar, Pladen, Tomi, Fairwhale) se pot scrie. Pentru Calvin Klein se scrie doar „CK”, iar colierul cu logo Lacoste apare ca „Colier luxos”.
- Pozele noi se micșorează la cel mult 1000 px pe latura lungă, JPEG de calitate 80, cu numele egal cu id-ul produsului.

## Comenzi
- Site-ul e pe GitHub Pages: repository accento-md/accento, adresa https://accento-md.github.io/accento/
- La „Trimite comanda”, pagina trimite comanda (JSON) la `ORDER_URL`, adresa /exec a unui Google Apps Script (Web app).
  Scriptul (Comenzi-Accento-AppsScript.gs) scrie un rând în foaia „Comenzi” și trimite notificare pe Telegram.
  Dacă ORDER_URL e gol sau trimiterea eșuează, clientul primește rezumatul cu „Copiază comanda”.

## Planuri de viitor
- Catalogul și stocul ar urma să fie într-un Google Sheet (foile „Produse” și „Stoc”), pe care site-ul îl citește.
