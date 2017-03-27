La strada è suddivisa in 2 3d differenti, uno per la collisione fisica mentre l'altro per la visualizzazione grafica.

 > :warning: queste righe sono quello che dovrà poi essere, al momento non è ancora così!

Questo è come funzionava rbr, non male come punto di partenza:

![idea](img/track_idea.png)

In pratica invece di assegnare un materiale **tarmac** colorato di grigio _(come ora)_ al 3d fisico, si assegna una texture come questa, dove in pratica è divisa in 16x16 quadratini dove per ognuno è possibile differenziare la tipologia di materiale.

### :question: Domande:
 * rbr aveva un sistema 'indicizzato', nel senso che si impostava una libreria di materiali _(nell'immagine si vede in basso a destra quali materiali)_ e poi si poteva pitturare la fisica sopra la grafica: ha senso o lo facciamo libero, in modo da avere per ogni ps le tipologie di materiale?
 Io farei così: un intestazione con l'elenco dei materiali da usare per la ps interessata e poi tutte le tex di quella prova fanno riferimento a quei materiali, così si può mantenerla standard per tutti ma si ha comunque la libertà di variare questa lista.
 * ragionando così viene fuori un paletto fondamentale: la corrispondenza 1:1 tra materiale fisico e materiale grafico, o per lo meno per le uv e la posizione dei materiali, se poi si vuole fare un 3d fisico più dettagliato e uno grafico meno, giocando poi sul bump, no problem ma per intenderci, se ho il materiale _tarmac_001_ avrò il suo fratello _tarmac_001_p_.

### Materiale grafico.
Dopo la lunga chiacchierata con @bardo78 non mi dispiace iniziare a lavorare con i materiali stradali stile rFactor:
[rFactor pdf sezione RealRoad](http://imagespaceinc.com/downloads/rf2/modsresources/rF2_Track_Technologyv3.pdf) e [rFactor wiki](http://wiki.rfactor.net/index.php?title=Shader_RealRoad)
Al momento la mia idea parte inizialmente con queste semplici cose qui:

stage | Tipo      | UV    | RGB            | Alpha
------|-----------|-------|----------------|------------------------
1     | Albedo    | 1     | Texture base   | Specular e wet maschera
2     | Multi map | 2     | Dettaglio      |
3     | Normal    | 1 o 2 | Bump per 1 o 2 |

Per i colori dei vertici:

 * **R**: displacement relativo all'usura dovuta al passaggio delle vetture precedenti: 1.0 indica che quel vertice subisce una variazione massima, mentre 0.0 indica che quel vertice non subisce praticamente variazioni.
 Questo valore viene usato per modificare all'avvio il 3d della speciale e per darlo poi in pasto alla fisica.
 * **G**: pulizia o gommatura della strada in quel punto: questo è un valore indicativo di quanto quel vertice subisce una pulizia/gommato col passaggio delle vetture: 1.0 indica un vertice in traiettoria, dove viene pulito/gommato maggiormente mentre 0.0 indica un vertice che non viene infulenzato dalla pulizia/gommatura della strada.
 Questo valore, a differenza del precedente è un moltiplicatore, che poi, durante la guida, in base al materiale fisico _(un materiale sterrato subisce una variazione di grip più sensibile rispetto ad un materiale asfalto)_.

### Superfici e pneumatici.

Pensavo a questo: dal lato superficie di avere un grip per ogni tipologia di gomma: grip asfalto, grip terra, ecc... e nello stesso modo avere un valore 0.0 ~ 1.0 per ogni pneumatico relativo alla superficie:

•      | gomma T | gomma G | gomma S
-------|---------|---------|---------
tarmac | 1.0     | 0.6     | 0.1
gravel | 0.7     | 1.0     | 0.3
mud    | 0.5     | 0.9     | 0.5
snow   | 0.1     | 0.3     | 1.0
ice    | 0.1     | 0.2     | 0.9

così sembrerebbe funzionare se non ragioniamo con il wet, perchè mentre la superficie è quella, il bagnato no, nel senso che potrebbe essere tarmac con poco bagnato o bagnatissimo, perciò mi pare ovvio avere un valore 0.0 ~ 1.0 di wet per ogni superficie, ma per le gomme? avere 2 valori che corrispondono a 0.0 ~ 1.0?

cioè:

•                        | gomma TD    | gomma TW    | gomma GD    | gomma GW
-------------------------|-------------|-------------|-------------|------------
tarmac *(wet 0.0 -> 1.0)*| 1.0 -> 0.6  | 1.0 -> 1.0  | 0.6 -> 0.7  | 0.7 -> 0.6 
gravel *(wet 0.0 -> 1.0)*| 0.7 -> 0.5  | 0.8 -> 0.5  | 1.0 -> 0.7  | 1.0 -> 1.0

dove in base al valore di wet, interpolo i due valori, nota, la gomma wet ha grip uguale ma avrà altre caratteristiche che la faranno scaldare troppo e usurare (se è bagnato è più freddo...)
