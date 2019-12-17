## Flow Example

Creeremo un flusso che sarà in grado di recuperare le previsioni meteo per i prossimi 5 giorni e se la temperatura massima supera i 16° invierà una mail con il dettaglio di data e orario e della temperatura massima.
 
Per creare un nuovo Flusso selezionare Flows dal menu a sinistra della console di Claudio e cliccare **ADD NEW FLOW** nella schermata che compare.

<hr>

![1](https://github.com/tony977/Demo/blob/master/1.png)

![2](https://github.com/tony977/Demo/blob/master/2.png)

<hr>

Si aprirà la schermata di configurazione iniziale composta da 4 step, nel primo si dovrà inserire il nome del flusso e la descrizione se necessaria.

<hr>


![3](https://github.com/tony977/Demo/blob/master/3.png)

<hr>

Il secondo step invece riguarda la scelta del **Trigger**, cioè l’azione che scatenerà il flusso. In questo esempio sceglieremo il trigger di tipo “_WebHook_”, un url che quando verrà richiamato attiverà il flusso da noi implementato. 

<hr> 

![4](https://github.com/tony977/Demo/blob/master/4.png) 

<hr>
 
In questo esempio andremo direttamente all’ultimo step poiché il terzo step riguarda la scelta dell’account utilizzato nel caso avessimo scelto un trigger di tipo Email, Gmail o Outlook. Rimandiamo alla sezione … per la spiegazione completa sui tipi di Trigger.

Nell’ultimo step configureremo il Trigger da noi scelto. 
Nel caso del WebHook sceglieremo se il metodo della request sarà di tipo GET o POST, se sarà richiesta un’autenticazione e se saranno previsti dei parametri di input (Rimandiamo alla sezione … per la spiegazione completa sul Trigger WebHook). 

Per semplificazione il trigger è stato così configurato: metodo GET, senza autenticazione e senza parametri d’ingresso, finita la configurazione clicchiamo su SUBMIT.

<hr> 

![5](https://github.com/tony977/Demo/blob/master/5.png) 

<hr>

Si aprirà l’editor del flusso. 
Nella colonna di sinistra, dov’è presente una lista di servizi già configurati, cliccare sul servizio Weather che restituirà una serie di metodi, trascinare il metodo “5 day weather forecast” all’interno del cerchio tratteggiato così come mostrato nelle figure seguenti:

<hr>

![6](https://github.com/tony977/Demo/blob/master/6.png) 
 
![7](https://github.com/tony977/Demo/blob/master/7.png)

<hr>


Si aprirà la schermata di configurazione del servizio Weather.
Selezionare lo Stato di cui si vuole verificare il meteo, il codice postale della località e l’unità di misura che si vuole utilizzare, cliccare sul bottone refresh relativo alla città:

<hr>

![8](https://github.com/tony977/Demo/blob/master/8.png)

<hr>

La sezione relativa alla città si riempirà automaticamente, una volta finito clicchiamo su SAVE.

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

Si aprirà la pagina di configurazione dell’Iterator, dove nella colonna di sinistra si avrà la sezione “Previous nodes” relativa agli output provenienti dai nodi precedenti. 

<hr>

![12](https://github.com/tony977/Demo/blob/master/12.png)

<hr>

Espandere il nodo Weather e nel menu a tendina trascinare l’output “List” all’interno del quadrato tratteggiato (Drag list here), salvare.

<hr>

![13](https://github.com/tony977/Demo/blob/master/13.png)

<hr>
 
Selezionare _**Condition **_nel menu delle Operations e trascinarla all’interno del cerchio tratteggiato.

<hr>

![14](https://github.com/tony977/Demo/blob/master/14.png)

<hr>

Nella schermata di configurazione di Condition nella colonna di sinistra, espandere il nodo su cui si vuole verificare la condizione

<hr>

![15](https://github.com/tony977/Demo/blob/master/15.png)

<hr>


