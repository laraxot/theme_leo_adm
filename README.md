# Leo Admin — tema legacy

Snapshot legacy di un pannello amministrativo Laravel (tema Leo Admin): codice storico conservato così com’è, con `Main_files/`, `Resources/`, `bootstrap/`, `storage/` e perfino `vendor/` e `node_modules/` committati.

## Perché esiste

Serve come archivio/riferimento del vecchio pannello: da consultare per recuperare viste e soluzioni, non come base per nuovi progetti.

## Cosa fa

- Applicazione Laravel storica in `Main_files/` (con il suo `composer.json` e README interni).
- Risorse frontend in `Resources/`.
- Dipendenze committate: `vendor/` e `node_modules/` presenti nel repository.

## Confini — cosa non fa

- Non è un tema Laraxot fila5 manutenuto: niente struttura moduli, niente branch `dev`.
- Non va usato come base per nuovi pannelli: per l’admin attuale c’è Filament 5 nei moduli Laraxot.
- Stato di funzionamento attuale da verificare.

## Stack e requisiti

- Laravel legacy (versione da verificare in `Main_files/composer.json`).
- Branch `master`, ultimo aggiornamento storico.

## Installazione e uso

Nessuna installazione supportata dichiarata: consultare `Main_files/README.md` per il contesto originale. Da verificare prima di qualsiasi riuso.

## Documentazione

README originale in `Main_files/README.md`.

## Sviluppo

- Branch di lavoro: `master`.
- Prima di modificare: leggere `docs/` se presente e rispettare le convenzioni Laraxot (moduli grandi e chiari, niente duplicati di dominio).
- Contributi via issue e pull request su GitHub, con descrizione del cambiamento e verifica effettuata.

## Licenza

Nessuna licenza dichiarata in root: da verificare prima di riuso o redistribuzione.
