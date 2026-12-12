# LOTT - Lotto (programma di gioco)

Regole generali: vedi la radice (`CLAUDE.md` e `97_REGOLE\`). Qui solo le differenze.
Salvataggi, bat e log: vedi `CLAUDE.md` della radice (cartelle libere `SALVATAGGI`, `BAT`, `LOG`).

## Scopo
(2 righe)

## Crate
- nome: `lott` (livello `08`, cartella `08_LOTT`, padre: nessuno (progetto))
- dipende solo da: `base_err` e dalle librerie di `02_BASE` (regola R2: mai da un altro progetto)
- tabelle possedute: nessuna per ora (prefisso oggetti Access `P08_LOTT_`)

## Comandi
- `cargo test -p lott`
- `cargo clippy -p lott -- -D warnings`

## Eccezioni alle regole generali
(nessuna)
