# Velox3D Preventivi

App Android gratuita per calcolare preventivi di stampa 3D su richiesta: materiale, grammi per pezzo, ore totali di stampa dallo slicer, prezzo finale con margine, spedizione o ritiro, storico preventivi con stati, magazzino bobine filamento con scarico automatico dei grammi e PDF del preventivo cliente in una sola pagina.

## Screenshot

| Preventivo | Preventivi generati |
|---|---|
| ![Pagina Preventivo con materiale ASA e prezzo consigliato](screenshots/preventivo.png) | ![Pagina Preventivi generati con schede, foto del pezzo e tasto Modifica](screenshots/preventivi-generati.png) |
| *Materiale, grammi, ore di stampa e prezzo consigliato sempre visibile.* | *Storico con stati, foto del pezzo, PDF e tasto Modifica.* |

| Magazzino bobine | Impostazioni |
|---|---|
| ![Pagina Magazzino con bobine, grammi e avviso in esaurimento](screenshots/magazzino.png) | ![Pagina Impostazioni con i costi dei materiali](screenshots/impostazioni.png) |
| *Bobine con grammi, posizione, costo reale e soglia di riordino.* | *Costi materiali, stampante, margine e spedizione predefinita.* |

| PDF del preventivo cliente |
|---|
| ![PDF cliente in una pagina con logo Velox3D, foto del pezzo e totale](screenshots/pdf-cliente.png) |
| *Una sola pagina A4 con logo a colori, foto del pezzo, voci e totale.* |

## Funzioni

- **Preventivo**: tipo di stampa monocolore/multicolore, 12 materiali (PLA, PETG, ABS, ASA, TPU e altri), grammi per pezzo × quantità, ore totali di stampa da slicer, modellazione, preparazione, post-lavorazione, sconto, urgenza, spedizione predefinita modificabile o ritiro, prezzo consigliato e costo per pezzo.
- **Preventivo cliente**: testo pronto da copiare e inviare, PDF in **una sola pagina** con logo a colori, foto del pezzo e riepilogo semplificato (tipo di stampa, materiali, quantità, ore, pezzi e piatti, totale con o senza spedizione). In fondo, link e pubblicità dell'app disattivabili nelle Impostazioni.
- **Foto del pezzo**: allegabile al preventivo corrente e a quelli salvati, anche in formato HEIC/HEIF del telefono (supportati: JPG, PNG, WebP, HEIC/HEIF, GIF); compare nel PDF cliente.
- **Preventivi generati**: pagina separata con storico, filtro per stato (Bozza, Inviato, Accettato, In lavorazione, Rifiutato, Completato), totali, coda di stampa e tasto **Modifica** per ricaricare, cambiare o rimuovere la foto ed eliminare il preventivo.
- **Magazzino**: bobine con marchio, tipo di filamento, colore, quantità, grammi rimasti, posizione, costo reale €/kg e avviso "in esaurimento"; scarico automatico dei grammi quando un preventivo viene accettato e riaccredito se torna indietro; report PDF del magazzino.
- **Catalogo stampanti**: 47 modelli delle marche più diffuse (gamma Bambu Lab completa) con foto e dati, inserimento manuale dei modelli mancanti e procedura guidata di configurazione alla prima apertura.
- **Impostazioni**: costi materiali, valore e vita utile stampante, consumo elettrico, manutenzione, manodopera, margine, ordine minimo, spedizione predefinita, pubblicità app sui preventivi e sezione suggerimenti.
- **Aggiornamenti**: l'app controlla le nuove versioni su GitHub e avvisa con notifica e banner.
- Funziona **offline**, nessun account, dati salvati solo sul telefono.

## Installazione

1. Scarica l'ultimo file `velox3d-calcolatore-preventivo.apk` dalla sezione **Releases** di questo repository.
2. Aprilo sul telefono Android e consenti l'installazione da questa origine quando richiesto.
3. Se Play Protect mostra un avviso, scegli "Installa comunque": l'app è firmata dall'autore ma non è sul Play Store.
4. Gli aggiornamenti si installano sopra la versione precedente senza perdere preventivi, magazzino e impostazioni.

Richiede Android 7.0 o superiore.

## Note

- Il costo macchina predefinito è €1,50/ora (ammortamento + elettricità + manutenzione con cuscinetto di sicurezza), modificabile nelle Impostazioni.
- La spedizione predefinita è €10, modificabile o disattivabile per il ritiro.
- I prezzi materiali delle Impostazioni si usano solo quando non è selezionata una bobina dal magazzino; con la bobina selezionata conta il suo costo reale €/kg.

Velox3D — stampa 3D su richiesta, Scafati (SA).
