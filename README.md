# Doomtrooper Snap

Gioco di carte nel browser in stile Marvel Snap, con i guerrieri del set base del CCG **Doomtrooper** (Mutant Chronicles).

Progetto amatoriale e non ufficiale. Le caratteristiche delle carte vengono da [doomtrooperdb.com](https://doomtrooperdb.com/en/sets/doomtrooper).

## Come si gioca

- La partita dura 6 turni e si gioca contro il computer su 3 **fortificazioni**, estratte a caso tra le 15 del set base, con mazzi da 12 carte.
- Al turno N hai N energia. Le fortificazioni si rivelano ai turni 1, 2 e 3.
- Le carte dei due giocatori si rivelano insieme. Vince chi ha più potere in 2 fortificazioni su 3.
- Le caratteristiche originali contano: nelle fortificazioni da **mischia** i guerrieri hanno +1 ogni 4 punti di Combattimento, in quelle da **scontro a fuoco** +1 ogni 4 punti di Tiro; l'**Armatura** riduce i malus nemici (−1 ogni 6 punti) e da 9 in su evita la distruzione; il **Valore** decide le fortificazioni in parità e aumenta il premio delle missioni.
- **Snap** raddoppia i cubi in palio; all'ultimo turno la posta raddoppia comunque. Ritirarsi costa la posta attuale.

## Contenuto

Ci sono tutte le **339 carte del set base** Doomtrooper.

- **84 guerrieri**, divisi tra Bauhaus, Capitol, Imperial, Mishima, Cybertronic, Fratellanza, Legione Oscura e Cartello. Costo e potere sono ricavati dalle caratteristiche originali (Combattimento, Tiro, Armatura, Valore), e le abilità sono riadattate allo stile Snap.
- **240 carte di supporto**: equipaggiamenti, Arte, Simmetria Oscura, carte speciali e missioni. Si giocano su un guerriero già schierato, tuo o nemico a seconda della carta. Le missioni danno cubi extra se a fine partita vinci quella fortificazione.
- **15 fortificazioni** (Heimburg, San Dorado, Fukido, Longshore, The HQ, The Cathedral, Secret HQ, le cinque Cittadelle, Foxhole, Installation e Spiked Barricade): sono il campo di battaglia, ognuna con il suo effetto, e mostrano la loro immagine se la carichi.
- 11 mazzi pronti (tra cui uno per ogni corporazione, la Fratellanza e la Legione Oscura) e un costruttore di mazzi, con filtri per fazione e per tipo di carta.

## Gioco online

Dal menu, **Gioca online** permette di sfidare un'altra persona (serve la versione su GitHub Pages o l'app installata):

- ci si registra con email, password e nome giocatore (Firebase Authentication);
- si **crea una stanza** e si manda il **codice** all'avversario, oppure ci si **unisce** a una stanza aperta; nella stanza entrambi scelgono il mazzo, possono inviarsi il link alle proprie immagini e premono "Sono pronto";
- i turni sono simultanei come in Snap: quando entrambi premono "Fine turno" le carte si rivelano su tutti e due gli schermi; gli effetti casuali usano un seme condiviso, così il risultato è identico per entrambi;
- Snap e ritirata funzionano anche online; cubi, vittorie e sconfitte online sono salvati nel profilo (Firestore).

La configurazione Firebase in `index.html` contiene solo identificativi pubblici del progetto; l'accesso ai dati è protetto dalle regole di sicurezza di Firestore.

## Immagini delle carte

Le illustrazioni originali **non sono incluse** nel repository. Puoi caricare le tue dalla schermata *Immagini carte*:

- puoi caricare più immagini insieme o un unico archivio ZIP o RAR;
- ogni file deve avere il nome della carta, ad esempio `max-steiner.jpg` o `Max Steiner.png`;
- puoi anche incollare il link Dropbox a un file ZIP o RAR con **Importa da link**: il link resta memorizzato e su un altro dispositivo basta premere *Aggiorna dal link* (funziona dalla versione su GitHub Pages; i link di Google Drive non sono supportati);
- con il **Ritaglio** puoi mostrare solo l'illustrazione e nascondere il testo originale stampato sulla carta: i cursori valgono per tutte le immagini e l'originale resta salvato;
- puoi dare a ogni mazzo uno **sfondo**: dalla schermata del mazzo (*Vedi le carte del mazzo → Scegli sfondo*) oppure includendo nello ZIP/RAR un file chiamato `sfondo-` più il nome del mazzo, ad esempio `sfondo-capitol.jpg`;
- puoi caricare **sfondi del campo di battaglia** (in *Immagini carte → Sfondi del campo di battaglia*, oppure nello ZIP/RAR con file il cui nome inizia per `campo`): a ogni partita ne viene scelto uno a caso;
- le immagini restano salvate solo nel browser da cui le carichi (IndexedDB).

## Installazione come app

Dalla versione su GitHub Pages, con Chrome o Edge, si può installare come app: usa l'icona *Installa* nella barra degli indirizzi, oppure *Menu → Installa Doomtrooper Snap*. Funziona anche offline e si aggiorna da sola quando sei online.

## Avvio

Il gioco è un unico file, `index.html`. Puoi aprirlo direttamente nel browser oppure pubblicarlo con GitHub Pages: *Settings → Pages → Deploy from a branch → main / (root)*.
https://herdomina-ita.github.io/doomtrooper-snap/
Servono due risorse esterne: i font Google, e JSZip da cdnjs, che viene scaricato solo quando importi uno ZIP. Per i RAR il gioco usa `unrar.js` (node-unrar-js, licenza MIT), incluso nel repository e caricato solo quando serve.
