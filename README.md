# Zombie Shelter

## Idea
Zombie Shelter e' un gioco di gestione da terminale ambientato durante un'apocalisse zombie. Il giocatore guida un rifugio e deve tenerlo in vita il piu' a lungo possibile, tra scorte che si esauriscono, guardie che non bastano mai e orde che arrivano nei momenti peggiori.

La simulazione procede da sola, con il tempo accelerato, e dal menu si puo' intervenire in qualsiasi momento: mandare nuove squadre a cercare provviste, assegnare altre guardie, controllare lo stato del rifugio o cambiare la velocita'.

## Come funziona il rifugio
- **Squadre di recupero**: escono a cercare cibo, acqua, medicine e munizioni. Non sempre tornano, e non sempre tornano a mani piene.
- **Magazzino**: ha uno spazio limitato per ogni risorsa. Quando e' pieno, chi rientra deve aspettare.
- **Cittadini**: ogni giorno consumano cibo e acqua. Se mancano, soffrono e possono morire.
- **Guardie**: si alternano sulle postazioni delle mura, che sono meno di quelle necessarie.
- **Attacchi**: ogni tanto arriva un'orda. L'esito dipende da quante postazioni sono coperte e da quante munizioni restano.
- **Registro eventi**: racconta in tempo reale cosa succede nel rifugio.

## Perche' questo progetto
Il rifugio e' un modo semplice per rappresentare tante cose che accadono nello stesso momento e che si contendono le stesse risorse. Permette di mettere in pratica gli argomenti del corso senza costruire qualcosa di troppo complicato:

- piu' attivita' che procedono insieme (concorrenza)
- chi produce risorse e chi le consuma (produttori e consumatori)
- spedizioni che richiedono tempo e possono fallire (asincronia)
- postazioni e porte che possono essere usate da pochi alla volta (sincronizzazione)
- molte simulazioni eseguite insieme per confrontare i tempi (parallelismo, facoltativo)

## Problemi che il progetto mette in scena
Alcuni dei problemi tipici della programmazione concorrente vengono provocati di proposito, per poi essere risolti:

1. **Race condition**: due squadre aggiornano le scorte nello stesso istante e i conti non tornano.
2. **Deadlock**: due squadre si bloccano a vicenda, una con la chiave della porta e l'altra con quella dell'armeria.
3. **Starvation**: il cibo finisce troppo in fretta e i cittadini restano senza.

## Aspetto
Il gioco e' solo testuale, ma pensato per essere piacevole da vedere: riquadri, barre di stato e colori, il tutto in ASCII e senza emoji.

```
+==================================================+
|           Z O M B I E   S H E L T E R            |
+==================================================+
|  [1] Avvia simulazione                           |
|  [2] Ferma simulazione                           |
|  [3] Stato del rifugio                           |
|  [4] Aggiungi scavenger / guardia                |
|  [5] Cambia velocita'                            |
|  [6] Statistiche finali                          |
|  [0] Esci                                        |
+==================================================+
```

Lo stato del rifugio e' una dashboard con le scorte come barre colorate (verde, giallo, rosso) e gli ultimi eventi in fondo.

```
+--------------------------------------------------+
| GIORNO 12 / 30              STATO: SOPRAVVIVENZA |
+--------------------------------------------------+
| Cibo      [##############------]  70/100         |
| Acqua     [########------------]  40/100         |
| Medicine  [###-----------------]  15/100         |
| Munizioni [##########----------]  50/100         |
+--------------------------------------------------+
| Cittadini vivi: 18   Guardie in turno: 3/5       |
+--------------------------------------------------+
| LOG                                              |
| [d12] Scavenger #2 e' tornato con 12 cibo        |
| [d12] ATTACCO! Orda da 40 zombie alle mura       |
| [d12] Difesa riuscita, -25 munizioni             |
+--------------------------------------------------+
```

## Tecnologie
C# con .NET 10, applicazione console, repository su GitHub. Sviluppo con il supporto di un agente AI.

## Struttura del repository

```text
ZombieShelter/
|-- docs/
|-- prompts/
|-- src/
|   |-- ZombieShelter.Console/
|   |   |-- bin/
|   |   |-- obj/
|   |   |-- Program.cs
|   |   `-- ZombieShelter.Console.csproj
|   `-- ZombieShelter.Domain/
|       |-- bin/
|       |-- obj/
|       |-- Class1.cs
|       `-- ZombieShelter.Domain.csproj
|-- README.md
`-- ZombieShelter.slnx
```

- `src/ZombieShelter.Console/` contiene il progetto dell'applicazione console.
- `src/ZombieShelter.Domain/` contiene il progetto della logica di dominio.
- `docs/` e `prompts/` sono attualmente vuote e pronte per la documentazione e i prompt del progetto.
- `bin/` e `obj/` contengono i file generati dalle compilazioni.
