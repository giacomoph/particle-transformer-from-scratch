# Regole permanenti

Progetto: Transformer da zero in PyTorch per la classificazione di eventi di fisica delle particelle (studio di fattibilità per la tesi).

## Git workflow automatico

Dopo ogni modifica completata o configurazione andata a buon fine, esegui automaticamente, senza aspettare che l'utente lo chieda:

1. `git add`
2. `git commit`, con un messaggio chiaro e descrittivo in formato Conventional Commits
3. `git push origin main`

Eccezione: non fare il push se l'utente dice esplicitamente di non farlo.

## Vincolo didattico

Non scrivere mai di tua iniziativa codice di reti neurali, Self-Attention, layer Transformer o training loop. Quelli li scrive l'utente, riga per riga, dal primo passo.
