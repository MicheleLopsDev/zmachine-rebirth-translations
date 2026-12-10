# Traduzioni amatoriali per Z-Machine Rebirth

Questo repository contiene i **pacchetti di traduzione** per [Z-Machine Rebirth](https://github.com/MicheleLopsDev/zmachine-rebirth). Sono traduzioni amatoriali e gratuite dei giochi supportati dall'app.

## Un lavoro separato e amatoriale

- Ogni traduzione è un lavoro **amatoriale**, fatto per passione e distribuito gratis.
- È **separata dall'app**: Z-Machine Rebirth funziona anche senza, e non contiene né i giochi né i loro testi.
- **Non contiene i giochi.** Serve il file originale della versione supportata, che ognuno si procura da sé.
- Non è affiliata né approvata dai proprietari dei giochi e dei marchi.

## Richieste di rimozione

Se sei titolare di diritti su un gioco e vuoi che la sua traduzione venga tolta, basta una semplice email a **sentieroluminoso@gmail.com**: il pacchetto viene rimosso. Chi ha il gioco può sempre crearsi la propria traduzione con i tool del progetto.

## Traduzioni disponibili

I pacchetti v3 usano l'accordo degli aggettivi: servono l'app 0.1.2-test o successiva, e la 0.1.3-test per l'accordo completo ("È già aperta", "Presa").

| Gioco | Versione del gioco | Lingua | Pacchetto |
| --- | --- | --- | --- |
| Zork I | release 88, serial 840726 | Italiano | `zork1-it-3.zip` |
| Zork II | release 48, serial 840904 | Italiano | `zork2-it-3.zip` |
| Zork III | release 17, serial 840727 | Italiano | `zork3-it-3.zip` |

Il testo originale di Zork I, II e III viene dal codice sorgente pubblicato da Microsoft con licenza MIT nel 2025 ([historicalsource](https://github.com/historicalsource)). Ogni pacchetto contiene la nota MIT in `LICENSE.txt`.

## Come si installa

**Dall'app:** nella libreria, sotto il gioco installato, tocca **Lingua** e scegli la lingua. L'app scarica il pacchetto e prima di installarlo ne controlla l'impronta SHA-256.

**A mano:** scarica lo zip dalla pagina [Releases](https://github.com/MicheleLopsDev/zmachine-rebirth-translations/releases) e importalo con **Importa una traduzione**, senza estrarlo.

Per tornare all'inglese, in **Lingua** scegli **Inglese (originale)**.

## Cosa c'è in un pacchetto

Ogni pacchetto è uno zip normale, senza password: chiunque può aprirlo e controllarlo.

| File | Contenuto |
| --- | --- |
| `pack.json` | Gioco, release, serial, lingua, versione del pacchetto e autori |
| `strings_<lingua>.json` | I testi tradotti |
| `LEGGIMI.txt` | Questa nota in breve |
| `LICENSE.txt` | La nota MIT del sorgente e la licenza della traduzione |

`index.json` è l'elenco che legge l'app: per ogni pacchetto riporta l'indirizzo e l'impronta SHA-256.

## Come si pubblica un pacchetto

Con i tool del repository dell'app:

```powershell
.\gradlew.bat -q :tools-extractor:run --args="--pack <strings_it.json> <versione> <autori> <email> <zork1-it-N.zip>"
.\gradlew.bat -q :tools-extractor:run --args="--index <index.json> <zork1-it-N.zip> https://github.com/MicheleLopsDev/zmachine-rebirth-translations/releases/download/zork1-it-N/zork1-it-N.zip Italiano"
```

Poi si crea la release `zork1-it-N` (N è la versione) con lo zip allegato e si fa il commit di `index.json`.

**Per togliere un pacchetto** si cancella la sua release e si toglie la sua riga da `index.json`. Le app non lo vedranno più.
