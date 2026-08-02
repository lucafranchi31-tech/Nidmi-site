# Sito Nidmi — pubblicazione

Sito statico, un solo file. Nessuna build, nessuna dipendenza da installare.

## La demo animata di "Come funziona"

Sta **subito dopo i vantaggi e prima dell'elenco delle professioni**: prima si dice perché, poi si fa vedere come, e solo dopo si mostra il catalogo.

Al posto di un video c'è una **dimostrazione animata in HTML e CSS**: pesa qualche kilobyte invece di qualche megabyte, resta nitida a ogni risoluzione, non ha bisogno di un player e si controlla col dito o col mouse. Sullo stesso fondo blu con la griglia tecnica, con i riquadri bianchi che fluttuano sopra.

Quattro scene, in loop:

1. **La ricerca** — "Perdita sotto il lavello, Milano" si scrive da sola nella barra, con le etichette di zona, foto allegate e urgenza
2. **I preventivi** — tre professionisti entrano uno dopo l'altro con nome, valutazione, distanza e prezzo
3. **La scelta** — quello scelto si accende di verde con "✓ Accettato", gli altri due sbiadiscono, e compare il pulsante *Paga in sicurezza*
4. **La custodia** — 380,00 € con la barra che sale al 30% (l'acconto) e **lì si ferma**, finché non arriva il tocco su *Conferma completamento*: solo allora riparte fino al 100% e compare l'avviso di saldo sbloccato. L'ordine conta, perché è tutta la promessa del prodotto: prima confermi, poi il professionista viene pagato

### Il tocco simulato

Alla fine di ogni scena l'elemento che la persona avrebbe premuto **si scurisce per un istante e da tutto il suo contorno parte un'onda che si espande**: il pulsante *Cerca*, la card del professionista scelto, *Paga in sicurezza*, *Conferma completamento*. Poi la scena cambia. Serve a far capire che ogni passaggio è una scelta di chi usa l'app, non un filmato che scorre da solo.

L'onda non è un cerchio: prende **forma, misura e raggio degli angoli del pulsante premuto**, e cresce di 13px esatti su ogni lato. Su un pulsante largo e basso questo richiede fattori di scala diversi sui due assi, calcolati al volo e passati al CSS come `--sx` e `--sy` — altrimenti un semplice `scale()` allargherebbe molto ai lati e quasi niente sopra e sotto. È un contorno vuoto con un alone morbido, non un blocco pieno, così non copre mai il testo del pulsante.

L'onda è **bianca**. Perché resti leggibile anche quando si espande sopra una superficie chiara — è il caso del pulsante *Cerca*, che sta dentro la barra bianca — al bordo bianco è affiancata una riga scura sottilissima: si nota solo dove serve e non sporca l'effetto sul fondo blu.

I bersagli e i tempi stanno nell'array `TAP`: `{sel:'.d-go', at:3000}` significa "tocca l'elemento `.d-go` dopo 3 secondi dall'inizio della scena". Il tocco rispetta la pausa — non scatta mai a demo ferma e riprende dal tempo che gli restava.

### Tempi

Il giro completo dura **16,2 secondi**, circa un quinto in meno della prima versione. Le durate delle singole scene stanno in `DUR` (4,2 / 3,6 / 3,2 / 5,2 secondi): la quarta è la più lunga perché deve far vedere l'acconto, l'attesa, il tocco e il saldo. Se cambi `DUR[3]`, ricordati di adeguare anche le percentuali di `@keyframes escrowFill` e il ritardo di `.d-toast`, altrimenti la barra torna a completarsi prima del tocco.

### Controlli

In alto quattro segmenti fanno da barra di avanzamento, come nelle storie: mostrano a che punto sei e sono cliccabili per saltare. **Anche i quattro passi scritti a fianco sono cliccabili** e portano alla scena corrispondente; quello attivo si illumina mentre gli altri restano in secondo piano.

La demo parte quando entra in vista e si ferma quando esce, va in pausa col mouse sopra o col focus da tastiera, e riprende esattamente da dove si era fermata. Con "riduci animazioni" attivo nel sistema operativo non parte da sola: resta sulla prima scena e si naviga a mano.

Didascalie nell'array `CAPS`, durate in `DUR` (millisecondi per scena), frase digitata in `FRASE`.

## L'hero

Il pannello laterale con il professionista finto e il riquadro della custodia **non c'è più**: davanti a una landing, un profilo palesemente inventato toglie credibilità invece di darne. L'hero è ora una **colonna sola centrata** — badge, titolo, barra di ricerca, scorciatoie, garanzie — su una fotografia a tutta larghezza velata dal gradiente di marca. Più corto di prima, quindi si arriva prima al contenuto.

## La sezione "Perché cambiare"

Sta **subito dopo la striscia dei numeri**, prima delle categorie: è l'argomento, quindi viene prima del catalogo.

Ogni riga è **una card sola divisa in due**: a sinistra, su fondo grigio, come si faceva prima; a destra, su bianco, come funziona adesso, con sotto una pastiglia verde che dice il beneficio in tre parole. Sulla giunzione c'è una freccia blu. Nessun testo barrato: nella parte grigia la parola chiave è semplicemente **più scura e in grassetto**, così la frase resta leggibile e l'accento si sente lo stesso.

In cima ci sono due schede: **Sono un cliente** / *Cerco un professionista* e **Sono un professionista** / *Cerco clienti*. Le icone sono disegnate in SVG a tratto sottile, non emoji, così restano identiche su ogni sistema. Quella scelta si riempie del gradiente di marca e mostra un segno di spunta in alto a destra. Cambiando scheda cambiano titolo, sottotitolo, tutte e cinque le righe e la frase finale.

Sotto i 620px le schede passano a impaginazione verticale — icona sopra, testo sotto — così i due titoli non si spezzano male sui telefoni stretti.

**Le leve per i professionisti** (non i costi di stampa, che quasi nessuno considera un problema grave):

| Riga | La leva |
|---|---|
| 1 | Riempire l'agenda: le richieste arrivano da sole, filtrate per zona e mestiere |
| 2 | Lavori qualificati: leggi il problema prima di muoverti, niente sopralluoghi a vuoto |
| 3 | Costo zero per farsi trovare: paghi solo sui lavori incassati |
| 4 | Visibilità permanente: portfolio e recensioni lavorano anche quando tu no |
| 5 | Certezza dell'incasso: il cliente paga prima, tu incassi a lavoro confermato |

Testi nell'oggetto `WHY`, diviso in `cliente` e `pro`. Ogni riga ha tre campi: `p` (prima, con `<em>` sulla parola da evidenziare), `a` (adesso) e `k` (la pastiglia).

## Le categorie e la loro finestra

Il catalogo copre **22 categorie**, di cui 14 in vetrina più una tessera finale a doppia larghezza — *E tutto il resto* — che elenca le altre e chiarisce che il sito non le mostra tutte. Metà sono fuori dal perimetro casa: lezioni private, benessere, salute, consulenza, eventi e foto. Anche la fisarmonica più in basso è stata riequilibrata: **12 aree, 117 professioni**, sei dentro casa e sei fuori.

**Le tessere aprono una finestra**, non fanno saltare la pagina. Dentro c'è quello che serve a decidere:

- quante persone fanno quel mestiere su Nidmi
- **cosa puoi chiedere** — l'elenco dei servizi dell'area
- **i prezzi tipici in Italia**, presi dalla guida prezzi che hai già in app, con la precisazione che il prezzo vero si concorda a preventivo fisso
- il pulsante di download, con la frase giusta per la categoria (*Trova idraulici vicino a te*, *Trova insegnanti vicino a te*)

Il prezzo in chiaro prima di chiedere il download è la leva: toglie l'unica obiezione seria di chi non ha mai usato un servizio così. Mentre la finestra è aperta lo sfondo non scorre, e si chiude con Esc, con la ✕ o cliccando fuori.

Per aggiungere una categoria basta una voce nell'array `CATS` con `serv`, `price`, `pl` e `kw`; mettendo `vetrina:false` resta fuori dalla griglia ma la ricerca continua a riconoscerla.

## Tema: i colori non cambiano mai, nemmeno in modalità notte

Tre difese, una sopra l'altra:

1. **Dichiarazione solo-chiaro** in due meta tag (`color-scheme` e il nome storico `supported-color-schemes`, che leggono Safari e le anteprime iOS meno recenti) più la stessa dichiarazione in CSS. Ferma l'auto-scurimento di Chrome Android e Samsung Internet e i controlli nativi scuri.
2. **Ogni sezione porta il proprio sfondo.** L'anteprima file di iPhone (Quick Look, quella che si apre da File o dagli allegati) in tema scuro ridipinge di nero il fondale della pagina ignorando le dichiarazioni. Prima alcune sezioni si appoggiavano al fondale e diventavano nere; ora nessun pixel della pagina dipende dal fondale — sezioni, pagina privacy e 404 hanno tutte uno sfondo proprio.
3. Verificato empiricamente: pagina aperta con tema scuro attivo **e fondale forzato a nero**, scansione completa di tutti i 15.000px — il nero visibile è sotto il 2% (testi e contorni), contro il 20-60% di prima.

Restano fuori portata solo le funzioni sperimentali attivate a mano (es. `chrome://flags` → Auto Dark Mode), che nessun sito può bloccare.

Se un domani vorrai una **vera modalità notte** — progettata, non invertita dal sistema — la strada è pronta: i colori sono variabili in `:root`, basta ridefinirle in `@media (prefers-color-scheme: dark)` e cambiare `only light` in `light dark`.

## Il pulsante unico di download

C'è **un solo pulsante** in tutto il sito, e si comporta da solo:

| Chi apre il sito | Cosa succede al click |
|---|---|
| iPhone / iPad | va direttamente all'App Store |
| Android | va direttamente a Google Play |
| Desktop | si apre un **codice QR** da inquadrare col telefono |
| Store non ancora configurati | si apre il modulo "avvisami al lancio" |

Il QR **non usa nessun servizio esterno**: è generato dentro la pagina e disegnato in SVG, quindi resta nitido a qualsiasi dimensione e continua a funzionare anche se un domani un servizio di terze parti chiude.

Il QR punta a **questa stessa pagina** con `?app=1`. Quando qualcuno lo inquadra, il sito si apre sul telefono, riconosce iOS o Android e rimbalza da solo sullo store giusto. In pratica ti sei costruito uno smart link in casa, senza abbonarti a Branch o AppsFlyer.

Non devi fare niente per attivarlo: compila `appStore` e `playStore` nel blocco `CONFIG` e funziona tutto.

## Il carosello dei lavori

La striscia di foto scorre da sola ogni 4,5 secondi e si ferma appena qualcuno ci passa sopra col mouse, la tocca o ci arriva col tab. Sotto ci sono le frecce, i puntini (quello attivo si allunga) e il contatore `1 / 6`. Si può navigare col dito, con le frecce, cliccando un puntino o con i tasti ← → da tastiera. Con "riduci animazioni" attivo nel sistema operativo, l'avanzamento automatico non parte.

Per aggiungere o togliere lavori basta modificare l'array `GAL` nel JavaScript: puntini e contatore si adeguano da soli.

## Il logo

Il marchio è **incorporato dentro la pagina** come immagine in base64 (icona da 160px, 14 KB): si vede sempre, anche aprendo `index.html` da solo, senza rete e senza la cartella. Sta in una variabile CSS in cima al file:

```css
--logo: url("data:image/png;base64,...");
```

Per sostituirlo un domani basta rigenerare quella riga. Nel frattempo `logo.png` (512px) resta nella cartella per l'icona iOS e `og.png` (1200×630) per l'anteprima nelle condivisioni.

**Il lockup si adatta allo spazio**, come nell'app:

| Larghezza | Cosa si vede |
|---|---|
| ≥ 400px | marchio + logotipo "nidmi" |
| < 400px | solo il marchio — il nome è già dentro l'icona, ripeterlo ruberebbe spazio al pulsante di download |

Il marchio compare in quattro punti: barra di navigazione (34px), footer, barra mobile e CTA finale (74px), più le due finestre modali. È reso come immagine di sfondo con `cover`, quindi resta nitido su schermi a qualsiasi densità.

**Il logotipo è minuscolo** — `nidmi`, con "mi" in arancio — perché così è disegnato nel marchio. Nel testo corrente il nome resta invece maiuscolo ("Nidmi"), come si fa normalmente per i marchi in minuscolo.

### Il font del logotipo

Il logo usa un carattere geometrico a terminali arrotondati. Sul sito è reso con **Quicksand 700**, il più vicino fra quelli disponibili gratuitamente, caricato con il solo sottoinsieme delle lettere che servono (`d`, `i`, `m`, `n`) — poche centinaia di byte invece di un font intero.

Se hai il file del carattere originale del logo, la sostituzione è di due righe: aggiungi un blocco `@font-face` che punta al file e cambia la variabile:

```css
--font-logo:"IlTuoFont","Quicksand","Inter",sans-serif;
```

Verifica però che la licenza copra l'uso **web**: è una licenza distinta da quella per le app, e non sempre è inclusa.

## Le immagini: il resto del sito è autosufficiente

Le prime versioni prendevano foto segnaposto da un servizio esterno (picsum.photos): quando quel servizio non rispondeva — file aperto in locale, rete assente o lenta — restavano i fondi scuri di riserva e **oltre metà dello schermo diventava quasi nera**, dando l'impressione di una "modalità notte" rotta.

Ora **il sito non dipende da nessun servizio di immagini**: gli sfondi delle tessere, della galleria e delle finestre sono gradienti di marca generati dentro la pagina (SVG in data-URI, funzione `PH` nel JavaScript — ogni nome produce sempre la stessa tonalità). Gli avatar nel badge dell'hero e nelle testimonianze sono cerchi colorati con le iniziali, come l'AvatarCircle dell'app. L'unica richiesta esterna rimasta è il font di Google, che se non carica lascia il posto al font di sistema senza danni visivi.

Verificato aprendo il file **a rete completamente spenta**: la parte quasi nera dello schermo nelle categorie è passata dal 62% al 5%, e ogni tessera mostra la sua tonalità.

**Quando avrai foto vere** (i lavori dei tuoi primi professionisti valgono più di qualsiasi stock): mettile in una cartella `img/` e cambia una riga in fondo a `index.html`:

```js
const PH = seed => "img/"+seed+".jpg";
```

I nomi file già previsti: `nidmi-idraulico`, `nidmi-elettricista`, `nidmi-imbianchino`, `nidmi-muratore`, `nidmi-falegname`, `nidmi-clima`, `nidmi-giardino`, `nidmi-traslochi`, `nidmi-pulizie`, `nidmi-lezioni`, `nidmi-benessere`, `nidmi-salute`, `nidmi-consulenza`, `nidmi-eventi`, `nidmi-altre`, più `nidmi-gal-bagno`, `nidmi-gal-cucina`, `nidmi-gal-elettrico`, `nidmi-gal-giardino`, `nidmi-gal-facciata`, `nidmi-gal-clima`. JPG, lato lungo ~1600px, sotto i 250 KB l'una. Se una foto manca, resta il gradiente di marca: la pagina non mostra mai buchi neri.

## Sistema visivo## Sistema visivo

Il CSS usa **gli stessi token dell'app** (`const B` in `Nidmi-Complete.jsx`), dichiarati in cima a `index.html` sotto `:root`:

| Variabile | Valore | Corrisponde a |
|---|---|---|
| `--navy` | `#0F1F3D` | `B.navy` |
| `--primary` | `#1E40AF` | `B.primary` |
| `--light` | `#3B82F6` | `B.light` |
| `--accent` | `#F59E0B` | `B.accent` |
| `--pale` / `--bg` / `--border` | `#EFF6FF` / `#F0F7FF` / `#DBEAFE` | idem |
| `--text` / `--muted` | `#0F172A` / `#64748B` | idem |
| `--pg` / `--ng` | gradienti Premium e Nedda | `PG` / `NG` |

Font: **Inter** (400→900), lo stesso stack dell'app. Raggi e ombre replicano i componenti reali: `Btn` (11px, ombra `0 4px 14px primary36`), `ProCard` (16px, bordo 1.5px, barra superiore 4px), nav navy da 52px con il logo 🔨 + `i`**Need** in accent.

**Se cambi un colore nell'app, cambialo qui in `:root`**: tutta la pagina si aggiorna.

---

## 1. Cosa modificare prima di pubblicare

Cerca e sostituisci **`nidmi.it`** con il tuo dominio in questi file:

| File | Dove |
|---|---|
| `index.html` | tag `canonical`, meta Open Graph, mail nel footer |
| `CNAME` | unica riga del file |
| `robots.txt` | riga `Sitemap:` |
| `sitemap.xml` | i due `<loc>` |
| `privacy.html` | indirizzi mail, ragione sociale, P.IVA |

Poi apri `index.html` e compila il blocco `CONFIG` in fondo:

```js
const CONFIG = {
  appStore : "",   // link App Store
  playStore: "",   // link Google Play
  webApp   : "",   // eventuale PWA
  waitlistEndpoint: ""  // endpoint per raccogliere le mail
};
```

**Se lasci i link vuoti**, tutti i pulsanti aprono automaticamente il modulo "avvisami al lancio" invece di portare in un vicolo cieco. È il comportamento giusto finché l'app non è sugli store.

Per raccogliere davvero le mail senza backend: crea un form gratuito su Formspree (o simile) e incolla l'URL in `waitlistEndpoint`. Senza endpoint il modulo mostra comunque il messaggio di conferma ma non salva nulla.

---

## 2. Pubblicare su GitHub Pages

1. Crea un repository **pubblico** (es. `nidmi-site`).
2. Carica il contenuto di questa cartella nella **radice** del repo — non dentro una sottocartella.
3. Repo → **Settings** → **Pages** → Source: `Deploy from a branch`, branch `main`, cartella `/ (root)`. Salva.
4. Sempre in **Pages** → **Custom domain**: scrivi il tuo dominio e salva.
5. Quando il DNS è propagato, spunta **Enforce HTTPS**.

Il file `.nojekyll` serve a impedire a GitHub di processare il sito con Jekyll. Non cancellarlo.

---

## 3. DNS su GoDaddy

Nel pannello GoDaddy: **Domini → il tuo dominio → Gestisci DNS**.

**Rimuovi** prima l'eventuale record `A` di parcheggio che GoDaddy crea di default (punta a un loro IP) e l'eventuale `CNAME www` verso `@`.

Poi aggiungi:

| Tipo | Nome | Valore | TTL |
|---|---|---|---|
| A | @ | `185.199.108.153` | 1 ora |
| A | @ | `185.199.109.153` | 1 ora |
| A | @ | `185.199.110.153` | 1 ora |
| A | @ | `185.199.111.153` | 1 ora |
| CNAME | www | `TUO-USERNAME.github.io` | 1 ora |

Il punto finale nel valore del CNAME lo aggiunge GoDaddy da solo.

Se vuoi anche IPv6, aggiungi quattro record `AAAA` su `@`: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`.

**Tempi:** la propagazione può richiedere fino a 24 ore, di solito molto meno. Il certificato HTTPS viene generato da GitHub solo dopo che il DNS risolve correttamente: se la spunta "Enforce HTTPS" resta grigia, aspetta e ricarica.

**Ordine importante:** imposta prima il dominio in GitHub Pages, poi il DNS su GoDaddy. Il contrario espone il sottodominio a essere occupato da altri.

---

## 4. Prima di lanciare le campagne

- [ ] Crea `og.png` (1200×630 px) e mettilo nella radice — è l'anteprima quando il link viene condiviso su WhatsApp, Facebook, Instagram.
- [ ] Verifica l'anteprima su [opengraph.xyz](https://www.opengraph.xyz).
- [ ] Se aggiungi Google Analytics o il pixel di Meta, ti serve un banner cookie: senza è una violazione GDPR e le campagne rischiano il blocco.
- [ ] Testa il flusso su un telefono vero, non solo in simulazione: il pulsante deve aprire lo store giusto.

---

## Struttura

```
index.html     il sito (HTML + CSS + JS, tutto qui dentro)
404.html       pagina di errore
privacy.html   informativa da completare
CNAME          dominio personalizzato
.nojekyll      disattiva Jekyll
robots.txt     indicizzazione
sitemap.xml    mappa del sito
```
