per cambiare la password personale a causa di un  [bug](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=721737) presente nel pacchetto NIS di Debian jessie occorre fare:

1. aprire un terminale 
2. digitare il comando:`ssh 10.0.0.254` dare invio
3. rispondere yes alla richiesta di fiducia del fingerprints... 
4. dare la password (attenzione !! mentre si digita la password i caratteri non vengono visualizzati, niente panico non è la tastiera che non funziona );
5. il prompt dei comandi è ora cambiato in `utente@server:~$` ...
6. digitare il comando `labsis-cambio-password` dare invio e seguire le istruzioni.
7. digitare il comando  `exit` 
8. ora avete cambiato la password !!

Il sistema pretende password "robuste" un po' noioso ma di moda !!