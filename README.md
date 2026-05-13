# Introduzione al framework Struts 1.x

👉 **Corso online:**
[Introduzione al framework Struts 1.x attraverso esempi (dicembre 2003)](https://stahe.github.io/it-struts1x-dec-2003/)

---

## Obiettivi

L'obiettivo di questo progetto è quello di esplorare il framework di sviluppo **Struts 1.x**, che ha avuto origine dal progetto Jakarta Struts della **Apache Software Foundation**.

Struts fornisce un framework standard per lo sviluppo di applicazioni web Java basate sul modello architettonico **MVC (Model–View–Controller)**.

Gli obiettivi didattici sono:

* Comprendere i principi del modello MVC
* Strutturare correttamente un'applicazione web Java
* Separare chiaramente la presentazione, la logica applicativa e l'accesso ai dati
* Implementare questa architettura utilizzando Servlet e JSP
---
## Il modello MVC
Il modello **MVC (Model–View–Controller)** mira a separare:
| Livello             | Ruolo                  |
| ------------------ | --------------------- |
| **View (V)**        | Interfaccia utente |
| **Controller (C)** | Logica applicativa   |
| **Model (M)**     | Accesso ai dati     |

Questa architettura è nota anche come **architettura a tre livelli**.

### 1️⃣ Vista – Interfaccia utente

* Tipicamente un browser web
* Può anche essere un'applicazione autonoma
* Invia richieste HTTP e formatta i risultati

### 2️⃣ Controller – Logica applicativa

* Elabora le richieste degli utenti
* Coordina le attività di elaborazione
* Richiama classi di business e fonti di dati

### 3️⃣ Modello – Fonti di dati

Può consistere in:
*
* Database
* File flat
* Servizi web
* Directory LDAP
* Qualsiasi altra fonte persistente
*
* L'obiettivo principale del modello MVC è mantenere una **forte indipendenza** tra questi tre livelli al fine di limitare l'impatto delle modifiche.
*
*
---

## MVC con Servlet e JSP

Quando si applica l'MVC con le tecnologie Java EE tradizionali (Servlet + JSP), l'architettura è organizzata come segue:

### 🔹 Controller
* Un **Servlet** funge da punto di ingresso dell'applicazione
* Centralizza le richieste HTTP

### 🔹 Logica di business
* Insieme di **classi di business**
* Implementa le regole funzionali

### 🔹 Accesso ai dati

* **Classi di accesso ai dati (DAO)**
* Interagiscono con i database o altri sistemi

### 🔹 Viste

* Pagine **JSP**
* Responsabili della presentazione

---

## Perché Struts?

Struts formalizza questa organizzazione:

* Centralizzando il controllo delle richieste
* Standardizzando la gestione delle azioni
* Facilitando la separazione dei compiti
* Strutturando le applicazioni web Java in modo industriale

Fornisce quindi un solido framework per lo sviluppo di applicazioni web che aderiscono rigorosamente all'architettura MVC.

---

## Destinatari

* Studenti di informatica
* Sviluppatori web Java
* Persone che desiderano comprendere l'architettura MVC applicata alle applicazioni web

---

## Tecnologie trattate:

* Java
* Servlet
* JSP
* Architettura MVC
* Framework Struts 1.x

---

## Licenza

Materiale didattico destinato all'uso accademico.

Serge Tahé, dicembre 2003