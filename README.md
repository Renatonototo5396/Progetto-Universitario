# 💰 Sistema di Gestione delle Spese Personali e del Budget

Applicazione console sviluppata in **Python 3** con database **SQLite** per la gestione delle spese personali, categorie e budget mensili.

---

## 📋 Funzionalità

- **Gestione Categorie** — Aggiungi categorie di spesa personalizzate
- **Inserimento Spese** — Registra spese con data, importo, categoria e descrizione
- **Budget Mensile** — Definisci limiti di spesa per categoria e mese
- **Report** — Visualizza statistiche, confronti budget/spese ed elenchi ordinati

---

## 🗂️ Struttura del Repository

```
PersonalExpenseSystem/
│
├── src/
│   └── main.py          # Codice sorgente principale
│
├── sql/
│   └── database.sql     # Script SQL: CREATE TABLE + INSERT dati esempio
│
├── demo/
│   └── demo_video.mp4   # Video dimostrativo del funzionamento
│
└── README.md
```

---

## ⚙️ Requisiti

| Requisito | Versione minima |
|---|---|
| Python | 3.8+ |
| sqlite3 | incluso nella libreria standard Python |

> **Nessuna libreria esterna da installare.** Il progetto usa esclusivamente moduli della libreria standard Python (`sqlite3`, `os`, `re`).

---

## 🚀 Istruzioni per l'esecuzione

### 1. Clona il repository

```bash
git clone https://github.com/nomeutente/PersonalExpenseSystem.git
cd PersonalExpenseSystem
```

### 2. Avvia il programma

```bash
python src/main.py
```

> Su alcuni sistemi potrebbe essere necessario usare `python3` al posto di `python`:
> ```bash
> python3 src/main.py
> ```

### 3. Prima esecuzione

Al primo avvio, il programma crea automaticamente il file `spese.db` nella directory corrente. Non è necessario eseguire manualmente lo script SQL.

---

## 🗄️ Schema del Database

Il database è composto da 3 tabelle:

```
categorie             spese                    budget_mensile
─────────────         ──────────────────────   ────────────────────────
id   PK               id           PK          id             PK
nome UNIQUE NOT NULL  data         NOT NULL     mese           NOT NULL
                      importo      CHECK > 0    categoria_id   FK → categorie
                      categoria_id FK NOT NULL  importo_budget CHECK > 0
                      descrizione  (opzionale)  UNIQUE(mese, categoria_id)
```

---

## 📌 Note

- Il database `spese.db` viene creato automaticamente nella cartella da cui si avvia il programma.
- Per ricominciare da zero, elimina il file `spese.db`.
- Per caricare i dati di esempio, esegui lo script SQL manualmente con un client SQLite.
