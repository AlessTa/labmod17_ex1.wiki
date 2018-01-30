# Tutorial Bicchiere
## Creazione Facce
### Per prima cosa ho usato lo strumento PLANE per creare due superfici da cui modellare la metà di una faccia del bicchiere.![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(178).png)
Ho ruotato una superficie rispetto all'altra di un angolo di bassa ampiezza.![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(179).png)
Ho scalato i lati alla base facendoli diventare più corti.![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(180).png)
Ho spostato i vertici superiori in avanti inclinando le superfici (operazione che ripeterò anche in seguito sulle altre superfici a seconda della forma originale dell'oggetto).
![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(181).png)
Ho utilizzato il comando SHIFT+MOVE per creare delle nuove superfici partendo dagli edges superiori.
![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(182).png)
Poi le ho unite in questo modo:
![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(183).png)
utilizzando lo snap VERTEX e poi il comando WELD per unire i vertici.
Dopo di che ho creato due superfici a partire dagli edges superiori e le ho unite utilizzando la stessa procedura indicata prima.![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(184).png)
Ho spostato il vertice centrale verso destra.
![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(186).png)
Ora la mezza faccia dovrebbe essere completa. Utilizzo quindi il comando SYMMETRY per completarla e, come fatto in precedenza, utilizzo il comando WELD per unire i vertici centrali.
![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(187).png)
Sposto il pivot dell'oggetto dove poi sarà il centro del bicchiere e da lì applico il comando ROTATE insieme a SHIFT, con attivo ANGLE SNAP TOGGLE a 40 gradi. Produco così 8 copie.
![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(188).png)
Ora seleziono solo gli edges ai lati delle varie facce e utilizzo ancora una volta il comando WELD.
Tramite il comando SCALE riduco il diametro del corpo centrale.
![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(189).png)
Aggiungo degli swift loop in corrispondenza delle zone più spigolose.
![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(190).png)
## Creazione Base
Ora utilizzo la vista bottom per occuparmi della base. Evidenzio tutti gli edges alla base e con il comando SCALE insieme al comando SHIFT creo una superficie di chiusura.
![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(196).png)
In corrispondenza del pivot creo un poligono da 36 lati con il comando NGON e uso EDIT POLY per riempire la superficie interna.![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(195).png)
Utilizzando di nuovo SHIFT+SCALE collego ogni vertice del poligono ad un punto della superficie di chiusura del bicchiere, aiutandomi sempre con WELD. ![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(208).png)
Fatto questo, collego i vertici opposti fra di loro con CONNECT e con CUT, facendo in modo di avere tutti poligoni con 4 vertici alla fine.![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(394).png)
## Creazione interno
Evidenzio tutti gli edges del bordo superiore e, sempre con SHIFT+SCALE, creo lo spessore interno.
![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(197).png)
Utilizzo la visualizzazione wireframe per facilitarmi e creo un poligono a 36 facce. ![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(200).png)
Con il comando SHIFT+MOVE creo due cilindri.
![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(201).png)
Del secondo seleziono gli edges sul bordo e con il comando SCALE aumento il diametro.
![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(202).png)
Unisco i vertici interni con quelli del bordo creato in precedenza utilizzando MOVE  e attivando lo snap VERTEX.
![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(203).png)![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(204).png)
Adesso, come ho fatto per la base, unisco i vertici del poligono interno, creando tutte facce quadrangolari.