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
