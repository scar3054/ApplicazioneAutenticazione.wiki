## DOCUMENTO DI SPECIFICA DEI REQUISITI SOFTWARE

>1.Introduzione
>>1.1 Propositi 
>>1.2 Obiettivi 
>>1.3 Definizioni, acronimi ed abbreviazioni 
>>1.4 Riferimenti 
>>1.5 Panoramica 
>2. Descrizione generale 
>>2.1 Prospettive del prodotto 
>>2.2 Funzionalità del prodotto 
>>2.3 Caratteristiche utente 
>>2.4 Vincoli generali 
>>2.5 Assunzioni e dipendenze 
>3. Requisiti specifici 
>>3.1 Requisiti di interfaccia esterna 
>>>3.1.1 Interfaccia utente 
3.1.2 Interfaccia hardware 
3.1.3 Interfaccia software 
3.1.4 Interfaccia di comunicazione 
>>3.2 Requisiti funzionali 
>>>3.2.1 Prenotazione Prima Visita 
>>>>3.2.1.1 Introduzione 
3.2.1.2 Input 
3.2.1.3 Elaborazione 
3.2.1.4 Output 
>>>3.2.2 Prenotazione Day Hospital
>>>>3.2.2.1 Introduzione 
3.2.2.2 Input 
3.2.2.3 Elaborazione
3.2.2.4 Output 
>>3.3 Requisiti di prestazione
>>3.4 Vincoli di progetto



>1. Introduzione
>>1.1 Propositi 
Il proposito di questo documento è quello di specificare i requisiti del sistema software “Fitness-Diary” per facilitarne la realizzazione e la validazione. Questo documento è redatto seguendo le indicazioni contenute nel documento “IEEE Recommended Practice for Software Requirements Specifications” avente riferimento IEEE Std 830-1993 (Revision of IEEE Std 830-1984).
>>1.2 Obbiettivi
L'obbiettivo è quello di consentire ad un'utente di poter tenere traccia delle calorie consumante giornalmente e di poter arrivare ad un'obbiettivo giornaliero calcolato tramite i dati inseriti dall'utente stesso durante la registrazione del suo account;l'utente una volta fatto il login sul suo account potrà inserire i cibi che assume con il relativo numero di calorie ed eliminarli dalla lista in caso di errore.
>>1.3 Definizioni, acronimi ed abbreviazioni
Nessuno.
>>1.4 Riferimenti 
Nessuno.
>>1.5 Panoramica 
La restante parte di questo documento contiene una descrizione dettagliata e approfondita delle funzionalità richieste al sistema software “Fitness-Diary” secondo gli obiettivi espressi al punto 1.2.
>2. Descrizione generale 
>>2.1 Prospettive del prodotto 
Il sistema software "Fitness-Diary" non è parte e non deve integrarsi in alcun sistema software, essendo un sistema completamente autonomo. 
>>2.2 Funzionalità del prodotto 
>>Il sistema software “Fitness-Diary” deve:
 >>1. Consentire una registrazione all'utente con l'inserimento dei vari dati personali e assicurarsi che un'utente con stessi dati o stesso nickname non sia già registrato.
>> 2. Far loggare correttamente l'utente e notificare l'utente nel caso questo sbagli ad inserire i dati.
 >>3. Tenere salvati i dati inseriti dall'utente nel suo account e la lista dei suoi cibi.
 >>4. Consentire all'utente di aggiungere alla lista il cibo assunto e il numero di calorie.
>> 5. Consentire all'utente di rimuovere un cibo dalla lista.
 >>6. Calcolare il numero di calorie da consumare giornalmente che l'utente deve assumere a seconda dei dati da lui inseriti.
>> 7. Consentire di sommare le calorie dei cibi inseriti.
>> 8. Consentire di sottrarre dal numero di calorie prefissate le calorie dei cibi inseriti dall'utente nella sua lista.
>> 9. Consentire all'utente di sloggarsi.
>
>>2.3 Caratteristiche utente 
Il sistema software “Fitness-diary” è rivolto ad una utenza con una basilare conoscenza informatica e con una certa volontà e responsabilità.
>>2.4 Vincoli generali
Registrarsi correttamente ad un'account altrimenti non si potrà usufruire dei servizi dell'app, ricordare la password utilizzata per la creazione del proprio account e non utilizzare un nome utente già in uso.
>3. Requisiti specifici 
>>3.1 Requisiti di interfaccia esterna 
>>>3.1.1 Interfaccia utente 
>Il sistema software “Fitness-Diary” deve essere dotato di un’interfaccia amichevole, con campi di testo,immagini, finestre,pulsanti,link. 
>>>3.1.2 Interfaccia hardware 
>Il sistema software “Fitness-Diary” non deve interfacciarsi con nessun sistema hardware.
>>>3.1.3 Interfaccia software 
>Il sistema software “Fitness-Diary” deve interfacciarsi con i server "fitness-diary" e "server-autenticazione" presenti sull'account repl.it del mio collaboratore con i link riportati di seguito[https://repl.it/@Shakirhs/fitness-diary],[https://repl.it/@Shakirhs/server-autenticazione].
>>>3.1.4 Interfaccia di comunicazione 
>Il sistema software “Fitness-Diary” non richiede l’uso di una particolare interfaccia di comunicazione.
>
>>3.2 Requisiti funzionali 
>>>3.2.1 Registrazione
>>>>3.2.1.1 Introduzione 
>>Consente ad un utente di registrarsi e creare il proprio account.
>>>>3.2.1.2 Input 
>>L'utente compila i campi di testo che richiedono nome utente,psw,nome,cognome,altezza,peso,sesso,età e cliccando sul pulsante "Registrati" si registra.
>>>>3.2.1.3 Elaborazione 
>>>Quando l'utente si registra fa richiesta al server dell'app che salva i dati e lo registra con il server di autenticazione.
>>>
>>>>3.2.1.4 Output
>>Creazione dell'account dell'utente. 
>>>
>>>3.2.2 Login
>>>>3.2.2.1 Introduzione
>>L'utente può accedere al suo account inserendo i dati da lui creati durante la fase di registrazione ed in caso i dati siano errati l'utente verrà notificato.
>>>>3.2.2.2 Input
>>L'utente compila i campi di testo relativi al nome utente e la password e clicca il pulsante "login".
>>>>3.2.2.3 Elaborazione
>>>L'app verifica i dati tramite il server di autenticazione.
>>>
>>>>3.2.2.4 Output
>>L'utente può accedere e usufruire dei servizi offerti dall'applicazione.
>>>
>>>3.2.3 Salvataggio
>>>>3.2.3.1 Introduzione
>>Il sistema salva l'account creato dall'utente e i dati inseriti nella sua pagina personale.
>>>>3.2.3.2 Input
>>Il sistema provvede autonomamente al salvataggio dei dati.
>>>>3.2.3.3 Elaborazione
>>>L'app salva sul database i dati.
>>>
>>>>3.2.3.4 Output
>>Se si esce dall'app e si rientra l'account creato potrà essere riutilizzato per loggare e al suo interno tutte le operazioni eseguite precedentemente sono rimaste com'erano prima dell'uscita dall'app.
>>>
>>>3.2.4 Inserimento
>>>>3.2.4.1 Introduzione
>>L'utente può aggiungere il cibo e le calorie dell'alimento relativo.
>>>>3.2.4.2 Input
>>L'utente compila i campi di testo inserendo il cibo ed il numero di calorie relative all'alimento e clicca sul pulsante "+" per aggiungere il tutto alla lista.
>>>>3.2.4.3 Elaborazione
>>>L'app aggiunge il tutto ad una lista.
>>>
>>>>3.2.4.4 Output
>>Alla lista viene aggiunto l'alimento e il suo numero di calorie.
>>>
>>>3.2.5 Rimozione
>>>>3.2.5.1 Introduzione
>>L'utente può rimuovere l'alimento dalla lista.
>>>>3.2.5.2 Input
>>L'utente cliccando sul pulsante "x" affianco all'alimento lo rimuove dalla lista.
>>>>3.2.5.3 Elaborazione
>>>L'app rimuove dalla lista ciò che si vuole.
>>>
>>>>3.2.5.4 Output
>>L'alimento viene tolto dalla lista.
>>>
>>>3.2.6 Calcolo calorie
>>>>3.2.6.1 Introduzione
>>Nel momento della creazione dell'account e del login nella tua pagina,in base al peso,l'altezza,l'età ed il sesso l'app calcola il numero di calorie da assumere giornalmente.
>>>>3.2.6.2 Input
>>L'applicazione calcola da sè il fabbisogno calorico in base ai dati inseriti.
>>>>3.2.6.3 Elaborazione
>>>L'app utilizza una formula matematica per calcolare il fabbisogno.
>>>
>>>>3.2.6.4 Output
>>L'utente può visualizzare il numero di calorie totali da assumere al giorno.
>>>
>>>3.2.7 Somma
>>>>3.2.7.1 Introduzione
>>L'app somma le calorie dall'utente inserite relative a ciascun cibo.
>>>>3.2.7.2 Input
>>L'utente inserisce le calorie relative a ciascun cibo che verranno sommate automaticamente dall'app.
>>>>3.2.7.3 Elaborazione
>>>L'app esegue la somma delle calorie relative agli alimenti nella lista.
>>>
>>>>3.2.7.4 Output
>>L'utente visualizza sulla pagina principale il numero di calorie totali da lui consumante fino a quel momento.
>>>
>>>3.2.8 Sottrazione
>>>>3.2.8.1 Introduzione
>>L'app toglie dal totale di calorie da consumare giornalmente quelle inserite dall'utente nella lista dei cibi.
>>>>3.2.8.2 Input
>>L'utente inserisce le calorie relative a ciascun cibo che verranno sottratte dal totale giornaliero da raggiungere automaticamente dall'app.
>>>>3.2.8.3 Elaborazione
>>>L'app esegue la sottrazione tra il totale delle calorie da raggiungere e le calorie assunte fino a quel momento.
>>>
>>>>3.2.8.4 Output
>>L'utente può visualizzare quante calorie rimangono da consumare per raggiungere l'obbiettivo giornaliero.
>>>
>>>3.2.9 logout
>>>>3.2.9.1 Introduzione
>>L'utente può uscire dal proprio account prima di chiudere l'app.
>>>>3.2.9.2 Input
>>Cliccando sul pulsante "logout" l'utente può uscire dal proprio account.
>>>>3.2.9.3 Elaborazione
>>>L'app cancella il token dalla sessione del browser.
>>>
>>>>3.2.9.4 Output
>>L'utente è ora uscito dal suo account e visualizza la pagina iniziale.
>>>
>
>>3.3 Requisiti di prestazione
>>Non sono richiesti particolari requisiti di prestazione.
>
>>3.4 Vincoli di progetto
>>Nessuno.
