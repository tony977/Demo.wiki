## Flow Example

Creeremo un flusso che sarà in grado di recuperare le previsioni meteo per i prossimi 5 giorni e se la temperatura massima supera i 16° invierà una mail con il dettaglio di data e orario e della temperatura massima.
 
Per creare un nuovo Flusso selezionare Flows dal menu a sinistra della console di Claudio e cliccare **ADD NEW FLOW** nella schermata che compare.

<hr>

![1](https://github.com/tony977/Demo/blob/master/1.png)

![2](https://github.com/tony977/Demo/blob/master/2.png)

<hr>

Si aprirà la schermata di configurazione iniziale composta da 4 step, nel primo si dovrà inserire il nome del flusso e la descrizione se necessaria:

<hr>


![3](https://github.com/tony977/Demo/blob/master/3.png)

<hr>

Il secondo step invece riguarda la scelta del **Trigger**, cioè l’azione che scatenerà il flusso. In questo esempio sceglieremo il trigger di tipo “_WebHook_”, un url che quando verrà richiamato attiverà il flusso da noi implementato. 

<hr> 

![4](https://github.com/tony977/Demo/blob/master/4.png) 

<hr>
 
In questo esempio andremo direttamente all’ultimo step poiché il terzo step riguarda la scelta dell’account utilizzato nel caso avessimo scelto un trigger di tipo Email (Gmail o Outlook). Rimandiamo alla sezione … per la spiegazione completa sui tipi di Trigger.

Nell’ultimo step configureremo il Trigger da noi scelto. 
Nel caso del WebHook sceglieremo se il metodo della request sarà di tipo _GET_ o _POST_, se sarà richiesta un’autenticazione e se saranno previsti dei parametri di input (Rimandiamo alla sezione … per la spiegazione completa sul Trigger WebHook). 

Per semplificazione il trigger è stato così configurato: metodo GET, senza autenticazione e senza parametri d’ingresso. Finita la configurazione clicchiamo su _SUBMIT_.

<hr> 

![5](https://github.com/tony977/Demo/blob/master/5.png) 

<hr>

Si aprirà l’editor del flusso. 
Nella colonna di sinistra, dov’è presente una lista di servizi già configurati, cliccare sul servizio Weather che restituirà una serie di metodi. Trascinare il metodo _“5 day weather forecast”_ all’interno del cerchio tratteggiato così come mostrato nelle figure seguenti:

<hr>

![6](https://github.com/tony977/Demo/blob/master/6.png) 
 
![7](https://github.com/tony977/Demo/blob/master/7.png)

<hr>


Si aprirà la schermata di configurazione del servizio Weather.
Selezionare lo Stato di cui si vuole verificare il meteo, il codice postale della località e l’unità di misura che si vuole utilizzare, cliccare sul bottone refresh relativo alla città:

<hr>

![8](https://github.com/tony977/Demo/blob/master/8.png)

<hr>

La sezione relativa alla città si riempirà automaticamente. Una volta finito clicchiamo su _SAVE_.

<hr>


![9](https://github.com/tony977/Demo/blob/master/9.png)

<hr>

Poiché l’output del servizio “Weather” è una List come mostrato nella figura seguente:

<hr>

![10](https://github.com/tony977/Demo/blob/master/10.png)

<hr>

nella sezione in basso dell’editor del flusso, quella relativa alle operations, trascinare l’Iterator all’interno del cerchio tratteggiato.

<hr>

![11](https://github.com/tony977/Demo/blob/master/11.png)

<hr>

Si aprirà la pagina di configurazione dell’Iterator, dove nella colonna di sinistra si avrà la sezione _“Previous nodes”_ relativa agli output provenienti dai nodi precedenti. 

<hr>

![12](https://github.com/tony977/Demo/blob/master/12.png)

<hr>

Espandere il nodo Weather e nel menu a tendina trascinare l’output “_List_” all’interno del quadrato tratteggiato (Drag list here) poi salvare.

<hr>

![13](https://github.com/tony977/Demo/blob/master/13.png)

<hr>
 
Selezionare _Condition _nel menu delle Operations e trascinarla all’interno del cerchio tratteggiato.

<hr>

![14](https://github.com/tony977/Demo/blob/master/14.png)

<hr>

Nella schermata di configurazione di Condition nella colonna di sinistra, espandere il nodo su cui si vuole verificare la condizione

<hr>

![15](https://github.com/tony977/Demo/blob/master/15.png)

<hr>

Espandere il campo Weather parameters, selezionare _“Maximum temperature at the moment”_ e trascinarlo all’interno di Field name

<hr>

![16](https://github.com/tony977/Demo/blob/master/16.png)

<hr>

Dal menu a tendina selezionare l’operatore desiderato, che in questo esempio sarà “_it’s greater than or equal to_”

<hr>

![17](https://github.com/tony977/Demo/blob/master/17.png)

<hr>

Nel Field _"Name"_ di destra inserire il parametro con cui si vuole verificare la condizione come mostrato nella figura seguente:

<hr>

![18](https://github.com/tony977/Demo/blob/master/18.png)

<hr>

Nella schermata dell’editor del "_Flow_" selezionare tra i servizi disponibili quello relativo all’Email:

<hr>

![19](https://github.com/tony977/Demo/blob/master/19.png)

<hr>

selezionare "_Gmail_":

<hr>

![20](https://github.com/tony977/Demo/blob/master/20.png)

<hr>

Trascinare il metodo _"Send email"_ all’interno del cerchio tratteggiato relativo al caso in cui la condizione sia verificata, cioè uguale a _true_

<hr>

![21](https://github.com/tony977/Demo/blob/master/21.png)

<hr>

Si aprirà la schermata di configurazione del servizio Gmail. Scegliere un account Gmail tra quelli disponibili o aggiungerne uno nuovo cliccando su “_Add an account_”.

<hr>

![22](https://github.com/tony977/Demo/blob/master/22.png)

<hr>

La sezione centrale è relativa all’email che verrà inviata nel caso si verificasse la condizione. Quindi riempire i campi con i valori che si desidera:

<hr>

![23](https://github.com/tony977/Demo/blob/master/23.png)

<hr>

Per rendere dinamico il messaggio si possono inserire al suo interno i parametri provenienti dai nodi precedenti, cioè quelli disponibili nella colonna di sinistra. Selezionare quello desiderato, che in questo esempio sarà “_Date_” e trascinarlo all’interno del messaggio

<hr>

![24](https://github.com/tony977/Demo/blob/master/24.png)

<hr>

Il risultato sarà il seguente:

<hr>

![24](https://github.com/tony977/Demo/blob/master/24.png)

<hr>

Selezionare il parametro “_Maximum temperature at the moment_” all’interno di “_Weather parameters_” e trascinarlo all’interno del messaggio:

<hr>

![25](https://github.com/tony977/Demo/blob/master/25.png)

![26](https://github.com/tony977/Demo/blob/master/26.png)

<hr>

Il nostro flusso è completo e il risultato finale è quello mostrato nella figura seguente:

<hr>

![27](https://github.com/tony977/Demo/blob/master/27.png)

<hr>

Nel menu a tendina “_History_” si avrà la storia delle modifiche apportate al flusso, selezionandone una tra quelle disponibili riporteremo il flusso a prima di quella modifica.

<hr>

![28](https://github.com/tony977/Demo/blob/master/28.png)

<hr>

Cliccare su _SAVE_ per salvare il flusso:

<hr>

![29](https://github.com/tony977/Demo/blob/master/29.png)

<hr>

 Cosi facendo verrà creata una versione del flusso che sarà disponibile nella sezione relativa alle versioni

<hr>

![30](https://github.com/tony977/Demo/blob/master/30.png)

<hr>

Fare click su _RUN_ per testare il corretto funzionamento del flusso

<hr>

![31](https://github.com/tony977/Demo/blob/master/31.png)

<hr>

Cliccare sulla sezione _LOGS_ 

<hr>

![32](https://github.com/tony977/Demo/blob/master/32.png)

<hr>

Si aprirà la schermata di visualizzazione dei vari test run effettuati, in particolare nella colonna "State" potremmo verificare se il _run_ è andato o meno a buon fine. Selezionare quello desiderato.

<hr>

![33](https://github.com/tony977/Demo/blob/master/33.png)

<hr>

Si aprirà il dettaglio del log selezionato:

<hr>

![34](https://github.com/tony977/Demo/blob/master/34.png)

<hr>

Cliccando ancora una volta sul dettaglio del log la schermata che apparirà sarà simile alla seguente:

<hr>

![35](https://github.com/tony977/Demo/blob/master/35.png)

<hr>

Dopo aver verificato il log e che quindi il Run sia andato a buon fine, possiamo cliccare sul pulsante _PUBLISH_ all’interno dell’editor del flusso, che renderà effettivo il Trigger e farà partire il flusso quando si verificherà l’evento.

<hr>

![36](https://github.com/tony977/Demo/blob/master/36.png)

<hr>