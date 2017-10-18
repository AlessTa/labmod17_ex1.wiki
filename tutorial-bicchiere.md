# Tutorial Bicchiere
## Creazione volume di base
### Per prima cosa si inserisce l'immagine dell'oggetto in un piano con le stesse dimensioni (o con dimensioni che ne rispettino le proporzioni). Poi si crea un cilindro a 9 facce, si converte in una Editable Poly, si sceglie Vertex come metodo di selezione, si cancella la faccia superiore e ne si scalano i bordi per rispettare la misura del bicchiere.
![](https://raw.githubusercontent.com/AlessTa/labmod17_ex1/master/img/tutorial/Screenshot%20(4).png)
### Dopo di che, scegliendo Edges come metodo di selezione, si scala la parte superiore del bicchiere, per creare la rientranza a metà del bicchiere.
![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(5).png)
## Creazione rientranze
### Adesso con il comando Swift Loop si aggiungono due Loop ai lati di ognuno dei 9 spigoli e uno al centro della parte rientrante.
![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(7).png)
### Poi con il comando Connect si uniscono i vertici creatisi per riprodurre le scanalature che caratterizzano il bicchiere.
![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(8).png)
### Utilizzando il metodo di selezione Polygon si spingono verso l'interno le facce appena sottostanti alle linee create con Connect.
![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(10).png)
### Si procede selezionando per ogni lato del bicchiere i poligoni che compongono la parte inferiore del volume (avendo cura di non selezionare quelle adiacenti agli spigoli) e spingendo anche questi all'interno.
![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(13).png)
### Correggere eventuali distorsioni.
![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(14).png)
### Si spingono ulteriormente verso l'altro i poligoni triangolati della rientranza e, con la selezione dei vertici, si sporta verso il basso il vertice centrale, per avvicinare la rientranza alla forma curva.
![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(16).png)
## Creazione spessore del vetro
### Ora si utilizza il comando Turbosmooth, si copia il volume ottenuto e si scala il secondo. Poi questo si pone al centro del primo volume, unendo il bordo del bicchiere esterno con quello del bicchiere interno, tramite il comando Extrude. Così si genera lo spessore del vetro.
### Come ultima cosa sempre con Swift Loop si aggiunge un Loop in prossimità del bordo del bicchiere così da renderlo meno smussato.![](https://github.com/AlessTa/labmod17_ex1/blob/master/img/tutorial/Screenshot%20(18).png)
