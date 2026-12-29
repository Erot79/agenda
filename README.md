# Agenda

An agenda for your Android phone: appointments, ToDo, alarms and notes. You can type, dictate, or send things from your Windows PC. Your data stays on your phone and your PC: nothing goes to the cloud.

| Download | For |
|---|---|
| [**Agenda.apk**](https://github.com/Erot79/agenda/releases/latest/download/Agenda.apk) | Android phone, version 14 or later |
| [**Agenda-PC-Setup.exe**](https://github.com/Erot79/agenda/releases/latest/download/Agenda-PC-Setup.exe) | Windows PC, optional; includes the Gmail extension for Chrome |

[English](#english) · [Italiano](#italiano)

## English

### 1. Phone

1. On the phone, open the **Agenda.apk** link above and download it. The browser may warn that this kind of file can be harmful: that's the standard message for apps from outside the Play Store.
2. Open the downloaded file. If asked, allow the browser to install apps, then go back. Tap **Install**, then **Open**. If Play Protect offers to scan the app, you can accept.
3. Agenda shows **Set up your phone**. Go through the steps one by one:
   - **Notifications**: Allow.
   - **Battery**: press **Remove limits** and choose **Allow**. Agenda's battery use **must not be managed automatically**, otherwise reminders can arrive late or not at all.
   - **Xiaomi settings**: see below.
   - **Full screen**: Allow, so the alarm shows over the lock screen.
   - **Test**: press **Test in 1 minute**, lock the phone and wait. It must ring.

Agenda starts in English. To change it: **Settings**, under **Lingua · Language**.

### 2. Xiaomi phones

> Not tested yet on a Xiaomi 17T Pro. These steps come from guides for HyperOS 3, and names or positions may differ a little. The one-minute test tells you if everything is right.

In the phone's **Settings > Apps > Manage apps > Agenda**:

- turn off **Pause app activity if unused**
- **Battery** (or **Power**): choose **No restrictions**
- turn on **Background autostart**. If it isn't there, look in **Settings > Apps > Permissions > Background autostart**; some phones don't have it
- **Other permissions**: allow **Show on Lock screen** and **Open new windows while running in the background**

If the test rings late or not at all, check these again first.

### 3. Windows PC (optional)

1. Download and open **Agenda-PC-Setup.exe**. The program isn't signed, so the browser may ask whether to keep it and Windows may show “Windows protected your PC”: press **More info**, then **Run anyway**.
2. Press **Install** and confirm the Windows request. Then press **Open Agenda** and **Link a phone**: a code appears.
3. On the phone, in Agenda: **Settings > Link to a PC**, and type the code. Phone and PC must be on the same Wi-Fi, set in Windows as a **private network**.

### 4. Gmail in Chrome (optional)

1. In Chrome on the PC, type `chrome://extensions` in the address bar.
2. Turn on **Developer mode**, at the top right.
3. Press **Load unpacked** and choose `C:\Program Files\Agenda PC\estensione-gmail`.

When you open an email in Gmail you'll see the **Agenda** button. The whole email, with links and images, goes into the appointment, ToDo or note. If you select a part first, only the subject and that part are sent. The attachments are sent too, unless you turn off **Attachments** next to **Send**; files stored on Google Drive are not. It works with Gmail only.

**What it can access:** the open Gmail page, the images and attachments of the emails you send, and the Agenda program on the same PC. In Chrome's details it appears as access to `mail.google.com`, `googleusercontent.com` and `localhost`. There's no Google sign-in and no password to enter: it uses the Gmail page you already have open. Each Windows user who wants it repeats these steps in their own Chrome.

### 5. Everyday use

- **From Gmail on the phone:** select the text, then **Share > Save to Agenda**. It is saved only when you press **Save**.
- **From the PC:** select something, then **Ctrl + right-click**. For files: right-click and **Send to notes** (on Windows 11 it's under **Show more options**).
- **Send an appointment or a ToDo to someone:** open it, tap the share symbol, then **Send to…** and choose WhatsApp or another app. The other person taps the file in the chat and presses **Save**. The first time, Android asks which app to use: choose **Agenda**, then **Always**. From then on, calendar files open in Agenda. If you chose another app by mistake: in the phone's settings open that app's page (for example **Apps > Calendar**), scroll down to **Open by default** and press **Clear defaults**. Then tap the file again. Names may differ a little from phone to phone. The two copies are separate: a later change on one phone doesn't reach the other. Agenda also opens invitations from other calendars, one event at a time.
- **Put your notes in order:** drag a note by the dots on its right. In the Home screen widget, tap one of the arrows at the top (up, down, to the top), tap the note to move, then tap the arrows until it is where you want it. Tap the note again to finish, or just wait 10 seconds. New notes go to the top; editing a note doesn't move it.
- **Sort by date:** the button at the top right of the appointment list and of the ToDo list puts the nearest first; a second tap reverses the list, a third one brings back your own order.
- **Favorites:** open a note and tap the star to add it to your favorites. The star at the top of the list, and the one in the widget, show only your favorites; tap it again to see them all.
- **Send a note to someone:** open the note, tap the share symbol, then **Send to…** and choose WhatsApp or another app. The file carries the text, the links and all the attachments, up to 1 GB. The other person taps the file, reads the note and presses **Save**: it goes into their notes. You both need Agenda 2.2 or newer. If the note is locked, Agenda asks for your fingerprint or PIN first, and the copy you send is not locked.
- **This morning, tonight, tomorrow:** if you say one of these without a time, Agenda uses the time you choose in **Settings**. If that time has already passed today, it asks you for one.
- **What a symbol does:** touch and hold it, on any screen, to read the explanation. In notes it appears by itself the first time: press **Continue** to go on. To see the explanations again: **Settings > Show them again**.
- **Backup:** **Settings > Backup on the PC**. It's encrypted with a password you choose: without that password it can't be opened.

### 6. Before an important alarm

The evening before, check that:

- the phone is on and charging
- in Agenda it is an **Alarm**, switched on, with the right day and time
- the phone's **alarm volume** is at least halfway up (if it is low, Agenda raises it while it rings, unless you turned this off)
- total silence and ultra battery saving are off
- in **Settings**, **Check and repair** finds nothing missing. Then press **Run the real test**, turn the screen off and wait: it must ring after one minute.

**What Agenda checks by itself:** every evening, no later than 22:00, and every time the phone starts, it checks notifications, exact times, full screen, volume, battery limits and automatic start. If something could stop an alarm, a notification tells you what, and **Open the setting** takes you there. If the app stops checking in for more than 12 hours while the phone is on the Wi-Fi, the program on the PC warns you.

**After a restart:** alarms ring even before you enter the SIM and phone PINs. You can snooze them or mark them as completed without unlocking. Until you unlock, only the names of alarms are shown: the text of appointments and ToDo items stays hidden.

**Limits:** Agenda can't ring if the phone is turned off. If the app is force-stopped from the phone's settings, it doesn't ring until you open it again.

### 7. Updates

- **Phone:** open the same link, download and install over the app. **Don't uninstall it first**: that would delete your data.
- **PC:** run the new **Agenda-PC-Setup.exe** over the old one, then in `chrome://extensions` press the reload arrow on Agenda.

## Italiano

### 1. Telefono

1. Dal telefono apri il link **Agenda.apk** qui sopra e scaricalo. Il browser può avvisare che questo tipo di file può essere dannoso: è il messaggio normale per le app fuori dal Play Store.
2. Apri il file scaricato. Se lo chiede, consenti al browser di installare app e torna indietro. Tocca **Installa**, poi **Apri**. Se Play Protect propone di analizzare l'app, puoi accettare.
3. Agenda parte in inglese. Per averla in italiano: **Settings**, alla voce **Lingua · Language**.
4. Nella schermata **Prepara il telefono** (**Set up your phone**) segui i passi uno per uno:
   - **Notifiche**: Consenti.
   - **Batteria**: premi **Togli i limiti** e scegli **Consenti**. La batteria di Agenda **non deve essere in gestione automatica**, altrimenti gli avvisi possono arrivare in ritardo o non arrivare.
   - **Impostazioni Xiaomi**: vedi sotto.
   - **Schermo intero**: Consenti, così la sveglia compare sopra il blocco.
   - **Prova**: premi **Prova tra 1 minuto**, blocca il telefono e aspetta. Deve suonare.

### 2. Telefoni Xiaomi

> Non ancora provato su uno Xiaomi 17T Pro. I passaggi vengono da guide per HyperOS 3: nomi e posizioni possono cambiare un po'. La prova di un minuto dice se è tutto a posto.

Nelle **Impostazioni** del telefono, **App > Gestisci app > Agenda**:

- spegni **Pause app activity if unused** (la sospensione dell'app se non la usi)
- **Batteria**: scegli **Nessuna restrizione**
- accendi **Background autostart** (l'avvio automatico in background). Se non c'è, cercalo in **Impostazioni > App > Autorizzazioni**; alcuni telefoni non ce l'hanno
- **Altre autorizzazioni**: consenti di mostrarsi sulla schermata di blocco e di aprire finestre in background

Se la prova suona in ritardo o non suona, ricontrolla prima queste voci.

### 3. PC Windows (facoltativo)

1. Scarica e apri **Agenda-PC-Setup.exe**. Il programma non è firmato, quindi il browser può chiedere se tenerlo e Windows può mostrare «PC protetto da Windows»: premi **Ulteriori informazioni**, poi **Esegui comunque**.
2. Scegli **Italiano**, premi **Installa** e conferma la richiesta di Windows. Poi premi **Apri Agenda** e **Collega un telefono**: compare un codice.
3. Sul telefono, in Agenda: **Impostazioni > Collega a un PC**, e scrivi il codice. Telefono e PC devono essere sulla stessa rete Wi-Fi, impostata in Windows come **rete privata**.

### 4. Gmail in Chrome (facoltativo)

1. In Chrome, sul PC, scrivi `chrome://extensions` nella barra degli indirizzi.
2. Accendi **Modalità sviluppatore**, in alto a destra.
3. Premi **Carica estensione non pacchettizzata** e scegli `C:\Program Files\Agenda PC\estensione-gmail`.

Quando apri una mail in Gmail compare il pulsante **Agenda**. La mail intera, con link e immagini, va nell'appuntamento, nel ToDo o nella nota. Se prima ne selezioni una parte, arrivano solo l'oggetto e quella parte. Arrivano anche gli allegati, a meno di spegnere **Allegati** accanto a **Invia**; i file che stanno su Google Drive no. Funziona solo con Gmail.

**A che cosa accede:** alla pagina di Gmail aperta, alle immagini e agli allegati delle mail che invii e al programma Agenda sullo stesso PC. Nei dettagli di Chrome si legge come accesso a `mail.google.com`, `googleusercontent.com` e `localhost`. Non c'è nessun accesso a Google da fare e nessuna password da inserire: usa la pagina di Gmail che hai già aperta. Ogni utente Windows che la vuole ripete questi passi nel suo Chrome.

### 5. Uso di tutti i giorni

- **Da Gmail sul telefono:** seleziona il testo, poi **Condividi > Salva in agenda**. Si salva solo premendo **Salva**.
- **Dal PC:** seleziona qualcosa, poi **Ctrl + tasto destro**. Per i file: tasto destro e **Invia alle note** (in Windows 11 sta in **Mostra altre opzioni**).
- **Mandare un appuntamento o un ToDo a un'altra persona:** aprilo, tocca il simbolo di condivisione, poi **Invia a…** e scegli WhatsApp o un'altra app. Chi lo riceve tocca il file nella chat e preme **Salva**. La prima volta Android chiede con quale app aprirlo: si sceglie **Agenda**, poi **Sempre**. Da lì in poi i file di calendario si aprono con Agenda. Se per errore hai scelto un'altra app: nelle impostazioni del telefono apri la scheda di quell'app (per esempio **App > Calendario**), scorri fino ad **Apri per impostazione predefinita** e premi **Cancella predefinite**. Poi tocca di nuovo il file. I nomi possono cambiare un po' da un telefono all'altro. Le due copie sono separate: una modifica fatta dopo su un telefono non arriva all'altro. Agenda apre anche gli inviti di altri calendari, un evento alla volta.
- **Mettere in ordine le note:** trascina una nota dai puntini a destra. Nel riquadro della schermata Home tocca una delle frecce in alto (su, giù, in cima), poi la nota da spostare, poi le frecce finché non è dove vuoi. Per finire tocca di nuovo la nota, oppure aspetta 10 secondi. Le note nuove vanno in cima; modificarne una non la sposta.
- **Ordinare per data:** il pulsante in alto a destra negli appuntamenti e nei ToDo mette in testa i più vicini; un secondo tocco inverte l'elenco, un terzo rimette il tuo ordine.
- **Note preferite:** apri una nota e tocca la stella per metterla tra le preferite. La stella in alto nell'elenco, e quella nel riquadro, mostrano solo le note preferite; un altro tocco le rimostra tutte.
- **Mandare una nota a un'altra persona:** apri la nota, tocca il simbolo di condivisione, poi **Invia a…** e scegli WhatsApp o un'altra app. Nel file ci sono il testo, i link e tutti gli allegati, fino a 1 GB. Chi lo riceve tocca il file, legge la nota e preme **Salva**: finisce tra le sue note. Serve Agenda 2.2 o più nuova a tutti e due. Se la nota è protetta, prima Agenda chiede l'impronta o il PIN, e la copia che mandi non è protetta.
- **Stamattina, stasera, domani:** se li dici senza un'ora, Agenda usa quella che scegli in **Impostazioni**. Se per oggi quell'ora è già passata, te ne chiede una.
- **Che cosa fa un simbolo:** tienilo premuto, in qualunque schermata, per leggere la spiegazione. Nelle note compare da sola la prima volta: premi **Prosegui** per andare avanti. Per rivedere le spiegazioni: **Impostazioni > Mostrale di nuovo**.
- **Copia di sicurezza:** **Impostazioni > Copia di sicurezza sul PC**. È cifrata con una password scelta da te: senza quella password non si apre.

### 6. Prima di una sveglia importante

La sera prima controlla che:

- il telefono sia acceso e in carica
- in Agenda sia una **Sveglia**, accesa, con il giorno e l'ora giusti
- il **volume della sveglia** del telefono sia almeno a metà (se è basso, Agenda lo alza finché suona, a meno che tu non l'abbia spento)
- il silenzio totale e l'ultra risparmio energetico siano spenti
- in **Impostazioni**, **Controlla e ripara** non trovi niente che manca. Poi premi **Fai la prova reale**, spegni lo schermo e aspetta: deve suonare dopo un minuto.

**Che cosa controlla da sola:** ogni sera, al più tardi alle 22, e a ogni accensione del telefono, Agenda controlla notifiche, orari esatti, schermo intero, volume, limiti della batteria e avvio automatico. Se qualcosa può impedire a una sveglia di suonare, una notifica dice che cosa, e **Apri l'impostazione** ti ci porta. Se l'app non si fa viva per più di 12 ore mentre il telefono è sul Wi-Fi, ti avvisa il programma sul PC.

**Dopo un riavvio:** le sveglie suonano anche prima di inserire i PIN della SIM e del telefono. Puoi rimandarle o segnarle come completate senza sbloccare. Finché non sblocchi si vedono solo i nomi delle sveglie: il testo di appuntamenti e ToDo resta nascosto.

**Limiti:** a telefono spento Agenda non può suonare. Dopo un arresto forzato dell'app dalle impostazioni del telefono non suona finché non la riapri.

### 7. Aggiornamenti

- **Telefono:** apri lo stesso link, scarica e installa sopra l'app. **Non disinstallarla prima**: si perderebbero i dati.
- **PC:** apri il nuovo **Agenda-PC-Setup.exe** sopra il vecchio, poi in `chrome://extensions` premi la freccia di ricarica su Agenda.

---

[Third-party licences](licenses/README.md)
