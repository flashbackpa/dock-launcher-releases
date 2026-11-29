# Dock Launcher

Launcher a dock per Windows 10/11, in stile macOS: icone che si ingrandiscono al passaggio del mouse, cartelle a comparsa, plugin.

*English summary below.*

## Funzioni principali

- Barra agganciata a un bordo dello schermo, con ingrandimento delle icone, etichette, sfondo Acrylic, sfocato, tinta o trasparente, colori diversi da attivo e inattivo.
- App, file, cartelle e indirizzi web; trascinamento per aggiungere e riordinare.
- Cartelle del dock a comparsa, anche annidate, e cartelle "dinamiche" che mostrano il contenuto di una cartella del disco (es. Download).
- Apertura delle cartelle al passaggio del mouse, chiusura automatica quando il mouse esce, nascondi automaticamente.
- Anteprima di immagini, video e audio passando il mouse sui file.
- Puntino sotto le app aperte, clic per portarle in primo piano.
- Plugin inclusi: **Clipboard** (cronologia degli appunti con ricerca, voci fissate, anteprime, scorciatoia Ctrl+Shift+V), **Programmi installati**, **Avvio automatico**.
- Temi di icone inclusi: WhiteSur e Fluent Emoji 3D.
- Icona nella tray e avvio con Windows facoltativo.

## Installazione

1. Scarica `DockLauncher-Setup-x.y.z.exe` dall'ultima [Release](https://github.com/flashbackpa/dock-launcher-releases/releases/latest).
2. Avvialo. L'installazione e' per il solo utente in `%LOCALAPPDATA%\Programs\DockLauncher`, non servono permessi di amministratore ne' Python.
3. Al primo avvio la barra contiene Esplora file e i tre plugin. Clic destro sulla barra per aggiungere elementi e cambiare le impostazioni.

Windows SmartScreen puo' avvisare perche' l'installer non e' firmato: "Ulteriori informazioni" > "Esegui comunque".

La configurazione e la cronologia della Clipboard sono in `%APPDATA%\dock`. Per disinstallare: Impostazioni > App > App installate > Dock Launcher; la disinstallazione chiede se cancellare anche `%APPDATA%\dock`.

## English

Dock Launcher is a macOS-style dock for Windows 10/11 (64-bit): magnifying icons, pop-up folders (also "live" folders that mirror a disk folder), media previews, autohide, running-app indicators and plugins (clipboard history, installed programs, startup manager). The user interface is in Italian.

Download `DockLauncher-Setup-x.y.z.exe` from the latest [release](https://github.com/flashbackpa/dock-launcher-releases/releases/latest) and run it: per-user install, no admin rights, no Python needed.

## Licenze

Il codice di Dock Launcher e' rilasciato con licenza MIT (vedi [LICENSE](LICENSE)). Questo repository contiene solo i pacchetti di installazione. I componenti di terze parti e le loro licenze sono elencati in [THIRD-PARTY.md](THIRD-PARTY.md); i testi completi sono installati nella cartella `licenses` del programma.

Creato da Roberto Agria e Claude.
