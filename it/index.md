# Murmel

> Murmel è l’app di dettatura gratuita per Mac e Linux. Scrive con te in ogni app, senza ehm e con le virgole al posto giusto.

Gratis. Per macOS 26 su Apple Silicon, anche per Linux (x86_64, arm64). https://atomicwastaken.github.io/murmel-app/it/

## Scarica

- [Mac (DMG)](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/Murmel.dmg)
- [Linux x86_64 (AppImage)](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-x86_64.AppImage)
- [Linux arm64 (AppImage)](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-aarch64.AppImage)

## Che cosa succede ai tuoi dati

- **Registrazione:** Viene eliminata dopo ogni dettatura, a meno che tu non la conservi per farla riascoltare. Dopo un arresto anomalo, Murmel la usa per recuperare il tuo testo.
- **Finestra:** Mentre detti, Murmel legge il testo intorno per scrivere bene i nomi. Non ne salva nulla e ignora i campi delle password.
- **Cronologia:** Si trova nella tua cartella utente. Puoi eliminarla quando vuoi.
- **Internet:** Solo per scaricare una volta i modelli vocali e di IA, per cercare aggiornamenti e quando detti una ricerca web. La ricerca di aggiornamenti si può disattivare.

## Tasti

- **Dettare:** Tieni premuto, parla, rilascia. Il testo appare dove si trova il cursore. Mac: fn. Linux: Ctrl destro.
- **Mani libere:** Rilascia e continua a parlare. Premi di nuovo il tasto di dettatura per finire. Mac: fn + Spazio. Linux: Ctrl destro + Spazio.
- **Dare un comando:** Tieni premuto e di’ che cosa deve succedere. «Rendilo più breve» modifica l’ultima dettatura. Mac: fn + ⌃. Linux: Ctrl destro + Ctrl sinistro.
- **Riscrivere:** Seleziona un testo, premi e scegli: più breve, più formale o come elenco. Mac: ⌃ + ⌘ + U. Linux: Ctrl + Super + U.
- **Incollare di nuovo:** Inserisce l’ultima dettatura in un altro punto. Mac: ⌃ + ⌘ + V. Linux: Ctrl + Super + V.
- **Nota:** Apre una piccola finestra per tutto ciò che non ha ancora un posto. Mac: ⌃ + ⌘ + M. Linux: Ctrl + Super + M.

## Domande e risposte

### Di quale computer ho bisogno?

Un Mac con Apple Silicon e macOS 26 o successivo. Oppure Linux con glibc 2.39 o successivo, per esempio Arch, Fedora o Ubuntu dalla 24.04. Le due versioni sanno fare le stesse cose.

### A che cosa serve l’IA?

Risolve le correzioni che fai parlando, trova il tono giusto e modifica il testo su richiesta. Sul Mac, Murmel usa Apple Intelligence o un modello scaricato, su Linux un modello scaricato. Funziona solo sul tuo computer. Senza, Murmel continua a togliere gli intercalari e a seguire il tuo dizionario.

### Funziona senza internet?

Sì, una volta scaricati i modelli. Il riconoscimento vocale occupa fino a 574 MB. Se vuoi l’IA, si aggiungono 3,4 o 5,2 GB.

### Quali lingue capisce?

Murmel è ottimizzato per italiano, inglese, tedesco, spagnolo, francese e portoghese brasiliano, anche nei comandi vocali e nell’app stessa. Scegli fino a tre lingue e Murmel riconosce quale stai parlando. Ne scrive anche altre, come l’olandese o il polacco, ma le ripulisce meno a fondo.

### Funziona davvero in ogni app?

Murmel può inserire testo quasi ovunque, tranne nei campi delle password. Riprendere i nomi dalla finestra e imparare parole nuove funziona nelle app che condividono il testo con le funzioni di accessibilità. Su Linux, Murmel impara anche in altre app come Discord, seguendo i tuoi tasti fino a due minuti dopo l’inserimento. Modificare l’ultima dettatura non funziona nei terminali.

### Perché servono le autorizzazioni?

Il microfono per ascoltare, l’accessibilità per inserire il testo e accorgersi del tasto. Se vuoi, puoi aggiungere gli appunti, così resta ciò che avevi copiato. Su Linux, Murmel ti aggiunge al gruppo input per accorgersi del tasto di dettatura. Questo vale poi per tutti i programmi che avvii: anche loro potrebbero leggere la tastiera.
