# To-Do List App
Questo è un piccolp progetto per gestire le attività quotidiane. L'ho realizzato usando Python con il framework flask e un database SQLite per salvare i dati.

## Funzionalità
- Aggiungere nuove attività alla lista.
- Modificare il testo delle attività.
- Cancellare le attività che non servono più.
- Interfaccia grafica ispirata a notion.

## Come avviarlo
1. Avere python sul proprio computer.
2. Installa le librerie necessarie scrivendo questo comando nel terminale:
   ```
   pip install -r requirements.txt
   ```
3. Avvia l'applicazione con questo comando:
   ```
   python app.py
   ```
4. Apri il browser e vai all'indirizzo: `http://127.0.0.1:5000`

## Struttura del progetto
- `app.py`: Contiene tutto il codice Python e la logica del server.
- `templates/`: Contiene le pagine HTML (`index.html` e `edit.html`).
- `static/`: Contiene i file di stile CSS e le icone di Bootstrap.
- `data/`: Qui viene salvato il file del database.

## Screenshots
![Home Page vuota](Screenshots/screenshot-2025-11-26_20-20-57.png)
![Aggiungi attività](Screenshots/screenshot-2025-11-26_20-24-14.png)
![Modifica attività](Screenshots/screenshot-2025-11-26_20-27-09.png)
