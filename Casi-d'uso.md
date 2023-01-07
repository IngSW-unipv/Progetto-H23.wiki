
 
-USE CASE R1: ORDINAZIONI
 
➔    Attore primario: Cliente
 
➔    Stakeholder e interessati:
●   	Cliente: si prenota, sceglie il tipo di menù e decide cosa ordinare.
●   	Personale: riceve l’ordine del cliente
 
➔    Precondizioni: cliente e personale dispongono dell’applicazione aggiornata. Il personale si identifica all’accesso.
 
➔    Successo garantito: l’ordine va a buon fine, viene mostrato il totale della scelta al cliente
 
➔    Basic Flow:
        	1.     	il cliente sceglie la voce “Prenota un tavolo” e richiede che gli venga riservato un tavolo, specificando il proprio nome e il numero di posti da riservare.
2.	Il cliente entra nel ristorante, si siede al tavolo, clicca sul tasto “Ho prenotato” e inserisce nell’applicazione il nome con cui ha prenotato;
3. 	al cliente vengono mostrati i menù tra cui può scegliere (all you can eat oppure a la carte) e fa la sua scelta;
4. 	Il cliente aggiunge i piatti che vuole ordinare dal menù scelto, selezionando le varie quantità delle pietanze e viene mostrato il totale ad ogni piatto aggiunto;
5. 	Il cliente invia l’ordine alla cucina confermando le sue decisioni;
6. 	il cliente vede sul tablet che l’ordine è in fase di elaborazione, attende quindi che la cucina completi l’ordine;
7. 	Il cliente può ripetere gli step 3 e 4 finché vuole;
8. 	Il cliente chiede il conto, dopo un certo tempo la prenotazione si cancella
 
➔    Alternative Flows:
*a. il cliente può non aver effettuato la prenotazione
1. 	In tal caso il cliente può selezionare un’opzione in cui non serve prenotarsi
2. 	il cliente definisce il numero di commensali, se la quantità di posti è consona a far sedere queste persone allora si procede con la scelta del menù (dal punto 2 - Basic Flow), altrimenti il cliente se ne deve andare.
*b. il cliente sbaglia a digitare il nome usato per la prenotazione:
1. 	al cliente compare un messaggio di errore che gli indica di riscrivere il nome.
 
*c. il cliente prova a scrivere un nome che non esiste tra le prenotazioni:
1. 	al cliente compare un messaggio di errore, può riscrivere il nome (vedi *b) oppure può optare per la voce “Senza prenotazione?” (vedi *a)
 
*d. il cliente prova ad ordinare un piatto di cui son finite le porzioni:
1. 	gli compare un messaggio di errore, non può aggiungerla al totale e deve aspettare che la cucina rifornisca la pietanza
 
*e.  il cliente per sbaglio clicca sul tasto “Faccio parte del personale”:
1.    Al cliente viene richiesto un identificativo dedicato al personale
2.   Il cliente si rende conto di essere in un menu sbagliato e preme sul tasto “torna indietro” e rifare la scelta tra cucina e cliente.
 
 
 
 
-USE CASE R2: AZIONI CUCINA
 
➔    Attore primario: personale ristorante
 
➔    Stakeholder e interessati:
●   	Personale: serve il cliente e modifica le quantità dei piatti
●   	Cliente: invia l’ordine
 
➔    Precondizioni: la cucina deve identificarsi
 
➔    Successo garantito: la cucina incrementa le quantità correttamente e serve i clienti nell’ordine corretto
 
➔    Basic Flow:
1. 	il personale inserisce il proprio identificatore
2. 	la cucina prepara le pietanze in base all’ordine di arrivo e una volta che il piatto è pronto notifica al cliente che sta arrivando
3. 	la cucina può aumentare le quantità degli alimenti
4. 	ripete i punti 2 e 3.
5. 	In aggiunta il personale può inserire il nome del cliente che prenota.
 
➔     Alternative flows:
*a. la cucina sbaglia il login:
1. 	compare un messaggio di errore, può inserire di nuovo il proprio identificatore
 
*b. la cucina per sbaglio clicca sul tasto “Sono un cliente”:
1. 	è possibile cliccare sul tasto “torna indietro” e rifare la scelta tra cucina e cliente
    		*c. la cucina prova ad inserire una prenotazione ma il ristorante è pieno
1. 	compare un messaggio di errore, dicendo che il cliente non può venire
 
 
 
 

