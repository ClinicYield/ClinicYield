# ClinicYield — Sistema di Gestione Finanziaria per Poliambulatorio Medico
## Documento di Specifica Tecnica e Funzionale

> **Versione:** 1.0.0  
> **Data:** Febbraio 2026  
> **Stato:** Bozza per il Team di Sviluppo  
> **Classificazione:** Confidenziale

---

## Indice

1. [Panoramica del Progetto](#1-panoramica-del-progetto)
2. [Obiettivi e Motivazioni](#2-obiettivi-e-motivazioni)
3. [Stack Tecnologico](#3-stack-tecnologico)
4. [Architettura del Sistema](#4-architettura-del-sistema)
5. [Modello dei Dati](#5-modello-dei-dati)
6. [Moduli Funzionali](#6-moduli-funzionali)
7. [API e Integrazioni Esterne](#7-api-e-integrazioni-esterne)
8. [Sicurezza e Conformità](#8-sicurezza-e-conformità)
9. [UI/UX e Design System](#9-uiux-e-design-system)
10. [Roadmap e Fasi di Sviluppo](#10-roadmap-e-fasi-di-sviluppo)
11. [Requisiti Non Funzionali](#11-requisiti-non-funzionali)
12. [Glossario](#12-glossario)

---

## 1. Panoramica del Progetto

**ClinicYield** è una piattaforma web SaaS dedicata alla gestione finanziaria e amministrativa di poliambulatori medici. Il sistema automatizza l'intero ciclo di vita economico delle prestazioni sanitarie: dall'erogazione della visita, al calcolo del compenso del medico, all'emissione della fattura elettronica, fino al monitoraggio degli incassi e alla reportistica direzionale.

### 1.1 Problema da Risolvere

La gestione manuale della fatturazione in un poliambulatorio è soggetta a:

- **Errori di calcolo** nei compensi medici (percentuali, affitti stanza, modelli misti)
- **Fatture dimenticate o emesse in ritardo**, con rischio di sanzioni fiscali
- **Insoluti non tracciati** che erodono la liquidità della struttura
- **Mancanza di visibilità in tempo reale** su crediti aperti e scadenze
- **Reportistica lenta e imprecisa** per la direzione
- **Rischio di non conformità** con la normativa sulla fatturazione elettronica (SDI)

### 1.2 Soluzione Proposta

ClinicYield centralizza e automatizza tutti questi processi, eliminando gli errori manuali e fornendo alla direzione una visione economica completa e in tempo reale della struttura.

---

## 2. Obiettivi e Motivazioni

### 2.1 Obiettivi Primari

| # | Obiettivo | Priorità |
|---|-----------|----------|
| 1 | Gestione anagrafica completa (pazienti, medici, prestazioni, assicurazioni, aziende) | 🔴 Alta |
| 2 | Registrazione e tracciamento di tutte le prestazioni erogate | 🔴 Alta |
| 3 | Calcolo automatico compensi medici (percentuale, affitto stanza, modello misto) | 🔴 Alta |
| 4 | Gestione incassi multi-canale (contanti, POS, bonifico, online) | 🔴 Alta |
| 5 | Tracciamento pagamenti parziali, acconti e insoluti | 🔴 Alta |
| 6 | Emissione fatture elettroniche e note di credito (SDI) | 🔴 Alta |
| 7 | Fatturazione continuativa ad assicurazioni e aziende convenzionate | 🔴 Alta |
| 8 | Monitoraggio crediti aperti e scadenze di pagamento | 🟡 Media |
| 9 | Report mensili compensi medici | 🟡 Media |
| 10 | Report economici per la direzione | 🟡 Media |
| 11 | Analisi fatturato per medico, specialità, stanza e periodo | 🟡 Media |

### 2.2 KPI di Successo

- Riduzione del tempo di emissione fatture del **90%**
- Azzeramento degli errori di calcolo compensi
- Visibilità in tempo reale su **100%** degli incassi e crediti
- Conformità al **100%** con la normativa SDI
- Riduzione degli insoluti non tracciati del **95%**

---

## 3. Stack Tecnologico

### 3.1 Frontend

| Tecnologia | Versione | Utilizzo |
|------------|----------|----------|
| **Next.js** | 15.x (App Router) | Framework React full-stack, SSR/SSG, routing, API routes |
| **React** | 19.x | UI Component Library |
| **TailwindCSS** | 4.x | Utility-first CSS framework |
| **shadcn/ui** | Latest | Componenti UI accessibili e personalizzabili |
| **Recharts** | 2.x | Grafici e visualizzazioni dati |
| **React Hook Form** | 7.x | Gestione form con validazione |
| **Zod** | 3.x | Schema validation e type safety |
| **date-fns** | 3.x | Manipolazione date |
| **Lucide React** | Latest | Icone SVG |

### 3.2 Backend

| Tecnologia | Versione | Utilizzo |
|------------|----------|----------|
| **Next.js API Routes** | 15.x | REST API endpoints (App Router) |
| **Drizzle ORM** | Latest | ORM type-safe per PostgreSQL |
| **NextAuth.js v5** | 5.x | Autenticazione e gestione sessioni |
| **Zod** | 3.x | Validazione dati server-side |

### 3.3 Database

| Tecnologia | Versione | Utilizzo |
|------------|----------|----------|
| **Neon DB** | Latest | PostgreSQL serverless, scalabile, branching |
| **Drizzle Kit** | Latest | Migrazioni schema database |

### 3.4 Infrastruttura e DevOps

| Tecnologia | Utilizzo |
|------------|----------|
| **Vercel** | Hosting e deployment (ottimizzato per Next.js) |
| **Neon DB** | Database serverless con autoscaling |
| **GitHub Actions** | CI/CD pipeline |
| **Sentry** | Error monitoring e performance |

### 3.5 Integrazioni Esterne

| Servizio | Utilizzo |
|----------|----------|
| **SDI (Sistema di Interscambio)** | Fatturazione elettronica obbligatoria |
| **Stripe / Nexi** | Pagamenti online e POS |
| **Aruba / Infocert** | Firma digitale fatture XML |
| **SMTP (Resend/SendGrid)** | Invio email fatture e notifiche |
| **PDF Generation (Puppeteer/React-PDF)** | Generazione PDF fatture |

---

## 4. Architettura del Sistema

### 4.1 Architettura Generale

```
┌─────────────────────────────────────────────────────────────┐
│                        CLINICYIELD                          │
│                    Next.js 15 App Router                    │
├─────────────────────────────────────────────────────────────┤
│  FRONTEND (React + TailwindCSS + shadcn/ui)                 │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐  │
│  │Anagrafica│ │Prestazioni│ │Fatturaz. │ │  Dashboard   │  │
│  │ Module   │ │  Module  │ │  Module  │ │  & Reports   │  │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────┘  │
├─────────────────────────────────────────────────────────────┤
│  API LAYER (Next.js API Routes / Server Actions)            │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐  │
│  │ Auth API │ │ CRUD API │ │Billing   │ │ Reports API  │  │
│  │(NextAuth)│ │(Drizzle) │ │ Engine   │ │  (Aggreg.)   │  │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────┘  │
├─────────────────────────────────────────────────────────────┤
│  BUSINESS LOGIC LAYER                                       │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐  │
│  │Compenso  │ │Fattura   │ │Incasso   │ │ Scadenzario  │  │
│  │Calculator│ │Generator │ │Tracker   │ │   Engine     │  │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────┘  │
├─────────────────────────────────────────────────────────────┤
│  DATABASE LAYER (Neon DB - PostgreSQL Serverless)           │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Drizzle ORM — Schema, Migrations, Query Builder     │  │
│  └──────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│  EXTERNAL INTEGRATIONS                                      │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐  │
│  │   SDI    │ │  Stripe  │ │  Email   │ │  PDF Engine  │  │
│  │(FattEle.)│ │  / Nexi  │ │(Resend)  │ │  (React-PDF) │  │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 Struttura Cartelle del Progetto

```
clinicyield/
├── app/                          # Next.js App Router
│   ├── (auth)/                   # Route group autenticazione
│   │   ├── login/
│   │   └── register/
│   ├── (dashboard)/              # Route group area protetta
│   │   ├── layout.tsx            # Layout con sidebar e navbar
│   │   ├── page.tsx              # Dashboard principale
│   │   ├── anagrafica/
│   │   │   ├── pazienti/
│   │   │   ├── medici/
│   │   │   ├── prestazioni/
│   │   │   ├── assicurazioni/
│   │   │   └── aziende/
│   │   ├── prestazioni-erogate/
│   │   ├── fatturazione/
│   │   │   ├── fatture/
│   │   │   ├── note-credito/
│   │   │   └── ciclo-attivo/
│   │   ├── incassi/
│   │   ├── compensi/
│   │   ├── scadenzario/
│   │   └── reports/
│   │       ├── economico/
│   │       ├── medici/
│   │       └── fatturato/
│   └── api/                      # API Routes
│       ├── auth/
│       ├── anagrafica/
│       ├── prestazioni/
│       ├── fatture/
│       ├── incassi/
│       ├── compensi/
│       └── reports/
├── components/                   # Componenti riutilizzabili
│   ├── ui/                       # shadcn/ui components
│   ├── forms/                    # Form components
│   ├── tables/                   # Data table components
│   ├── charts/                   # Chart components
│   └── layout/                   # Layout components
├── lib/                          # Utility e configurazioni
│   ├── db/                       # Drizzle ORM setup
│   │   ├── schema/               # Schema tabelle DB
│   │   └── migrations/           # Migrazioni DB
│   ├── auth/                     # NextAuth config
│   ├── billing/                  # Business logic fatturazione
│   │   ├── compenso-calculator.ts
│   │   ├── fattura-generator.ts
│   │   └── sdi-client.ts
│   ├── validations/              # Zod schemas
│   └── utils/                    # Helper functions
├── hooks/                        # Custom React hooks
├── types/                        # TypeScript type definitions
└── public/                       # Asset statici
```

---

## 5. Modello dei Dati

### 5.1 Schema Entità-Relazione (ERD)

```
UTENTI ──────────────── RUOLI
  │
  ├── MEDICI ──────────── SPECIALITA
  │     │
  │     ├── MODELLI_COMPENSO
  │     └── STANZE
  │
  ├── PAZIENTI ────────── ASSICURAZIONI
  │     │                 AZIENDE_CONVENZIONATE
  │     └── PRESTAZIONI_EROGATE
  │           │
  │           ├── FATTURE ──────── RIGHE_FATTURA
  │           │     │
  │           │     ├── PAGAMENTI
  │           │     ├── NOTE_CREDITO
  │           │     └── SCADENZE
  │           │
  │           └── COMPENSI_MEDICO
  │
  └── PRESTAZIONI (catalogo)
```

### 5.2 Tabelle Principali

#### `utenti`
```sql
- id                UUID PRIMARY KEY
- email             VARCHAR(255) UNIQUE NOT NULL
- nome              VARCHAR(100) NOT NULL
- cognome           VARCHAR(100) NOT NULL
- ruolo             ENUM('admin', 'segreteria', 'contabile', 'medico', 'direzione')
- password_hash     TEXT NOT NULL
- attivo            BOOLEAN DEFAULT true
- created_at        TIMESTAMP DEFAULT NOW()
- updated_at        TIMESTAMP DEFAULT NOW()
```

#### `medici`
```sql
- id                UUID PRIMARY KEY
- utente_id         UUID FK -> utenti (nullable, per accesso app)
- codice_fiscale    VARCHAR(16) UNIQUE NOT NULL
- partita_iva       VARCHAR(11)
- nome              VARCHAR(100) NOT NULL
- cognome           VARCHAR(100) NOT NULL
- specialita_id     UUID FK -> specialita
- telefono          VARCHAR(20)
- email             VARCHAR(255)
- iban              VARCHAR(34)
- modello_compenso  ENUM('percentuale', 'affitto_stanza', 'misto')
- percentuale       DECIMAL(5,2)          -- es. 40.00 = 40%
- affitto_fisso     DECIMAL(10,2)         -- importo fisso mensile
- percentuale_mista DECIMAL(5,2)          -- % per modello misto
- affitto_misto     DECIMAL(10,2)         -- affitto per modello misto
- attivo            BOOLEAN DEFAULT true
- note              TEXT
- created_at        TIMESTAMP DEFAULT NOW()
```

#### `pazienti`
```sql
- id                UUID PRIMARY KEY
- codice_fiscale    VARCHAR(16) UNIQUE NOT NULL
- nome              VARCHAR(100) NOT NULL
- cognome           VARCHAR(100) NOT NULL
- data_nascita      DATE
- sesso             ENUM('M', 'F', 'Altro')
- indirizzo         TEXT
- cap               VARCHAR(10)
- citta             VARCHAR(100)
- provincia         VARCHAR(2)
- telefono          VARCHAR(20)
- email             VARCHAR(255)
- assicurazione_id  UUID FK -> assicurazioni (nullable)
- azienda_id        UUID FK -> aziende_convenzionate (nullable)
- note              TEXT
- attivo            BOOLEAN DEFAULT true
- created_at        TIMESTAMP DEFAULT NOW()
```

#### `prestazioni` (catalogo)
```sql
- id                UUID PRIMARY KEY
- codice            VARCHAR(50) UNIQUE NOT NULL
- nome              VARCHAR(255) NOT NULL
- descrizione       TEXT
- specialita_id     UUID FK -> specialita
- prezzo_base       DECIMAL(10,2) NOT NULL
- iva_percentuale   DECIMAL(5,2) DEFAULT 0.00  -- 0% per prestazioni sanitarie
- durata_minuti     INTEGER
- attivo            BOOLEAN DEFAULT true
- created_at        TIMESTAMP DEFAULT NOW()
```

#### `prestazioni_erogate`
```sql
- id                UUID PRIMARY KEY
- paziente_id       UUID FK -> pazienti NOT NULL
- medico_id         UUID FK -> medici NOT NULL
- prestazione_id    UUID FK -> prestazioni NOT NULL
- stanza_id         UUID FK -> stanze
- data_erogazione   TIMESTAMP NOT NULL
- prezzo_applicato  DECIMAL(10,2) NOT NULL
- sconto_percentuale DECIMAL(5,2) DEFAULT 0.00
- sconto_importo    DECIMAL(10,2) DEFAULT 0.00
- importo_finale    DECIMAL(10,2) NOT NULL
- tipo_pagante      ENUM('privato', 'assicurazione', 'azienda_convenzionata')
- assicurazione_id  UUID FK -> assicurazioni (nullable)
- azienda_id        UUID FK -> aziende_convenzionate (nullable)
- stato             ENUM('erogata', 'fatturata', 'pagata', 'insoluta', 'annullata')
- note              TEXT
- created_at        TIMESTAMP DEFAULT NOW()
```

#### `fatture`
```sql
- id                UUID PRIMARY KEY
- numero_fattura    VARCHAR(50) UNIQUE NOT NULL  -- es. FT-2026-0001
- tipo              ENUM('fattura', 'nota_credito', 'proforma')
- data_emissione    DATE NOT NULL
- data_scadenza     DATE
- paziente_id       UUID FK -> pazienti (nullable)
- assicurazione_id  UUID FK -> assicurazioni (nullable)
- azienda_id        UUID FK -> aziende_convenzionate (nullable)
- intestatario_tipo ENUM('paziente', 'assicurazione', 'azienda')
- imponibile        DECIMAL(10,2) NOT NULL
- iva               DECIMAL(10,2) DEFAULT 0.00
- totale            DECIMAL(10,2) NOT NULL
- totale_pagato     DECIMAL(10,2) DEFAULT 0.00
- totale_residuo    DECIMAL(10,2) GENERATED ALWAYS AS (totale - totale_pagato)
- stato             ENUM('bozza', 'emessa', 'inviata_sdi', 'accettata_sdi', 'pagata', 'parzialmente_pagata', 'scaduta', 'insoluta', 'annullata')
- sdi_id            VARCHAR(255)          -- ID univoco SDI
- sdi_stato         ENUM('non_inviata', 'in_attesa', 'accettata', 'rifiutata', 'scartata')
- xml_fattura       TEXT                  -- XML FatturaPA
- pdf_url           TEXT                  -- URL PDF su storage
- nota_credito_ref  UUID FK -> fatture (nullable, per note di credito)
- metodo_pagamento  ENUM('contanti', 'pos', 'bonifico', 'online', 'misto')
- created_at        TIMESTAMP DEFAULT NOW()
- updated_at        TIMESTAMP DEFAULT NOW()
```

#### `righe_fattura`
```sql
- id                UUID PRIMARY KEY
- fattura_id        UUID FK -> fatture NOT NULL
- prestazione_erogata_id UUID FK -> prestazioni_erogate
- descrizione       TEXT NOT NULL
- quantita          DECIMAL(10,2) DEFAULT 1
- prezzo_unitario   DECIMAL(10,2) NOT NULL
- sconto_percentuale DECIMAL(5,2) DEFAULT 0.00
- imponibile        DECIMAL(10,2) NOT NULL
- iva_percentuale   DECIMAL(5,2) DEFAULT 0.00
- iva_importo       DECIMAL(10,2) DEFAULT 0.00
- totale            DECIMAL(10,2) NOT NULL
- ordine            INTEGER DEFAULT 0
```

#### `pagamenti`
```sql
- id                UUID PRIMARY KEY
- fattura_id        UUID FK -> fatture NOT NULL
- data_pagamento    DATE NOT NULL
- importo           DECIMAL(10,2) NOT NULL
- metodo            ENUM('contanti', 'pos', 'bonifico', 'online')
- riferimento       VARCHAR(255)          -- es. numero bonifico, transazione POS
- note              TEXT
- registrato_da     UUID FK -> utenti
- created_at        TIMESTAMP DEFAULT NOW()
```

#### `compensi_medici`
```sql
- id                UUID PRIMARY KEY
- medico_id         UUID FK -> medici NOT NULL
- periodo_mese      INTEGER NOT NULL      -- 1-12
- periodo_anno      INTEGER NOT NULL
- prestazioni_count INTEGER DEFAULT 0
- fatturato_lordo   DECIMAL(10,2) DEFAULT 0.00
- compenso_calcolato DECIMAL(10,2) DEFAULT 0.00
- modello_applicato ENUM('percentuale', 'affitto_stanza', 'misto')
- dettaglio_calcolo JSONB                 -- breakdown dettagliato
- stato             ENUM('bozza', 'confermato', 'pagato')
- data_pagamento    DATE
- note              TEXT
- created_at        TIMESTAMP DEFAULT NOW()
```

#### `assicurazioni`
```sql
- id                UUID PRIMARY KEY
- ragione_sociale   VARCHAR(255) NOT NULL
- partita_iva       VARCHAR(11) UNIQUE NOT NULL
- codice_fiscale    VARCHAR(16)
- indirizzo         TEXT
- cap               VARCHAR(10)
- citta             VARCHAR(100)
- provincia         VARCHAR(2)
- email             VARCHAR(255)
- pec               VARCHAR(255)
- codice_sdi        VARCHAR(7)            -- Codice destinatario SDI
- condizioni_pagamento TEXT
- giorni_pagamento  INTEGER DEFAULT 30    -- gg pagamento standard
- attivo            BOOLEAN DEFAULT true
```

#### `aziende_convenzionate`
```sql
- id                UUID PRIMARY KEY
- ragione_sociale   VARCHAR(255) NOT NULL
- partita_iva       VARCHAR(11) UNIQUE NOT NULL
- codice_fiscale    VARCHAR(16)
- indirizzo         TEXT
- cap               VARCHAR(10)
- citta             VARCHAR(100)
- provincia         VARCHAR(2)
- email             VARCHAR(255)
- pec               VARCHAR(255)
- codice_sdi        VARCHAR(7)
- tipo_convenzione  ENUM('pacchetto', 'tariffa_ridotta', 'rimborso')
- condizioni_pagamento TEXT
- giorni_pagamento  INTEGER DEFAULT 30
- attivo            BOOLEAN DEFAULT true
```

#### `stanze`
```sql
- id                UUID PRIMARY KEY
- nome              VARCHAR(100) NOT NULL
- numero            VARCHAR(20)
- piano             VARCHAR(20)
- specialita_id     UUID FK -> specialita
- affitto_orario    DECIMAL(10,2)
- affitto_giornaliero DECIMAL(10,2)
- affitto_mensile   DECIMAL(10,2)
- attivo            BOOLEAN DEFAULT true
```

#### `specialita`
```sql
- id                UUID PRIMARY KEY
- nome              VARCHAR(100) UNIQUE NOT NULL
- descrizione       TEXT
- colore_hex        VARCHAR(7)            -- per UI calendario
- attivo            BOOLEAN DEFAULT true
```

---

## 6. Moduli Funzionali

### 6.1 Modulo Anagrafica

#### 6.1.1 Gestione Pazienti
- **Lista pazienti** con ricerca full-text (nome, cognome, CF), filtri per assicurazione/azienda
- **Scheda paziente** con storico prestazioni, fatture, pagamenti e saldo
- **Creazione/modifica paziente** con validazione CF e dati obbligatori
- **Import massivo** da CSV/Excel
- **Associazione** a assicurazione o azienda convenzionata

#### 6.1.2 Gestione Medici
- **Lista medici** con stato attivo/inattivo e specialità
- **Scheda medico** con configurazione modello compenso:
  - **Percentuale pura**: il medico riceve X% del fatturato delle sue prestazioni
  - **Affitto stanza**: il medico paga un affitto fisso mensile/giornaliero/orario
  - **Modello misto**: combinazione di percentuale + affitto stanza
- **Storico compensi** mensili con dettaglio calcolo
- **Configurazione IBAN** per pagamento compensi

#### 6.1.3 Gestione Prestazioni (Catalogo)
- **Catalogo prestazioni** con codice, nome, prezzo base, specialità, durata
- **Gestione IVA**: le prestazioni sanitarie sono generalmente esenti IVA (art. 10 DPR 633/72)
- **Prezzi differenziati** per tipologia di pagante (privato, assicurazione, azienda)
- **Attivazione/disattivazione** prestazioni

#### 6.1.4 Gestione Assicurazioni
- **Anagrafica completa** con dati fiscali e SDI
- **Condizioni di pagamento** personalizzate
- **Storico fatture** emesse all'assicurazione

#### 6.1.5 Gestione Aziende Convenzionate
- **Anagrafica completa** con tipo convenzione
- **Tariffe personalizzate** per prestazione
- **Ciclo di fatturazione** configurabile (mensile, settimanale, a consumo)

---

### 6.2 Modulo Prestazioni Erogate

#### 6.2.1 Registrazione Prestazione
- **Form rapido** di registrazione con:
  - Selezione paziente (autocomplete)
  - Selezione medico e stanza
  - Selezione prestazione dal catalogo
  - Data e ora erogazione
  - Prezzo applicato (modificabile rispetto al base)
  - Eventuale sconto
  - Tipo pagante (privato / assicurazione / azienda)
- **Calcolo automatico** importo finale
- **Stato iniziale**: "erogata" (non ancora fatturata)

#### 6.2.2 Lista Prestazioni
- **Vista tabellare** con filtri per: data, medico, paziente, stato, tipo pagante
- **Azioni rapide**: fattura singola, fattura multipla, annulla
- **Indicatori visivi** di stato (erogata, fatturata, pagata, insoluta)

#### 6.2.3 Aggregazione per Fatturazione
- **Selezione multipla** di prestazioni per emissione fattura cumulativa
- **Raggruppamento automatico** per paziente/assicurazione/azienda
- **Preview fattura** prima dell'emissione

---

### 6.3 Modulo Fatturazione

#### 6.3.1 Emissione Fatture

**Fattura a Paziente Privato:**
- Intestata al paziente con CF
- Numerazione progressiva automatica (es. FT-2026-0001)
- Righe con prestazioni erogate
- Calcolo IVA automatico (0% per prestazioni sanitarie esenti)
- Metodo di pagamento
- Generazione PDF e XML FatturaPA

**Fattura ad Assicurazione:**
- Intestata all'assicurazione con P.IVA
- Riepilogo prestazioni del periodo (mensile o a consumo)
- Condizioni di pagamento dell'assicurazione
- Invio automatico via SDI al codice destinatario

**Fattura ad Azienda Convenzionata:**
- Intestata all'azienda con P.IVA
- Ciclo di fatturazione configurato per l'azienda
- Dettaglio prestazioni per dipendente/paziente

#### 6.3.2 Fatturazione Elettronica (SDI)

> ⚠️ **Requisito critico di conformità normativa**

- **Generazione XML FatturaPA** conforme alle specifiche dell'Agenzia delle Entrate
- **Firma digitale** del file XML (integrazione con provider certificato)
- **Invio al SDI** tramite canale accreditato
- **Gestione stati SDI**: non inviata → in attesa → accettata / rifiutata / scartata
- **Gestione notifiche SDI**: ricevuta consegna, notifica esito
- **Conservazione digitale** obbligatoria a norma di legge (10 anni)
- **Notifica automatica** al team in caso di rifiuto/scarto SDI

#### 6.3.3 Note di Credito
- **Emissione nota di credito** a storno totale o parziale di una fattura
- **Collegamento** alla fattura originale
- **Aggiornamento automatico** del saldo del cliente
- **Invio SDI** della nota di credito

#### 6.3.4 Proforma
- **Emissione proforma** (non fiscalmente rilevante) per preventivi
- **Conversione proforma → fattura** con un click

#### 6.3.5 Numerazione Fatture
- **Numerazione progressiva** per anno solare
- **Prefissi configurabili** (FT = fattura, NC = nota credito, PF = proforma)
- **Reset automatico** al 1° gennaio di ogni anno
- **Garanzia di unicità** e continuità numerazione

---

### 6.4 Modulo Incassi

#### 6.4.1 Registrazione Pagamenti
- **Pagamento totale** di una fattura
- **Pagamento parziale / acconto**: registrazione con importo parziale e aggiornamento automatico del residuo
- **Metodi di pagamento**:
  - 💵 **Contanti**: registrazione manuale con eventuale resto
  - 💳 **POS**: con riferimento transazione
  - 🏦 **Bonifico**: con data valuta e riferimento
  - 🌐 **Online** (Stripe/Nexi): con ID transazione automatico
  - 🔀 **Misto**: combinazione di più metodi
- **Ricevuta di pagamento** generabile in PDF

#### 6.4.2 Tracciamento Insoluti
- **Identificazione automatica** delle fatture scadute non pagate
- **Aging report**: 0-30gg, 31-60gg, 61-90gg, >90gg
- **Solleciti automatici** via email (configurabili: 1°, 2°, 3° sollecito)
- **Cambio stato** manuale: insoluto → in contenzioso

#### 6.4.3 Riconciliazione Bancaria
- **Import estratto conto** (CSV/OFX) per riconciliazione semi-automatica
- **Matching automatico** bonifici ↔ fatture aperte per importo e riferimento

---

### 6.5 Modulo Compensi Medici

#### 6.5.1 Calcolo Automatico Compensi

Il motore di calcolo supporta tre modelli:

**Modello A — Percentuale Pura:**
```
Compenso = Σ(importo_prestazioni_medico) × (percentuale / 100)
```
Esempio: Medico con 40% su €5.000 di fatturato → Compenso = €2.000

**Modello B — Affitto Stanza:**
```
Compenso_struttura = Affitto_fisso_mensile (il medico paga alla struttura)
Guadagno_medico = Σ(importo_prestazioni_medico) - Affitto_fisso
```
Esempio: Affitto €800/mese, fatturato €3.000 → Guadagno medico = €2.200

**Modello C — Misto (Percentuale + Affitto):**
```
Compenso = max(Affitto_minimo, Σ(fatturato) × percentuale)
```
Oppure configurabile come:
```
Compenso = Σ(fatturato) × percentuale - Affitto_stanza
```

#### 6.5.2 Report Compensi Mensili
- **Calcolo automatico** a fine mese (o su richiesta)
- **Dettaglio per prestazione** con data, paziente, importo, quota medico
- **Riepilogo mensile** con totali
- **Esportazione PDF** del prospetto compensi per il medico
- **Storico** compensi per anno/mese
- **Stato pagamento** compenso (da pagare / pagato)

---

### 6.6 Modulo Scadenzario

- **Vista calendario** delle scadenze di pagamento
- **Lista scadenze** ordinate per data con filtri
- **Indicatori di urgenza**: verde (>30gg), giallo (15-30gg), arancio (1-15gg), rosso (scaduta)
- **Notifiche push/email** automatiche per scadenze imminenti
- **Azioni rapide**: registra pagamento, invia sollecito, proroga scadenza

---

### 6.7 Modulo Reports e Analytics

#### 6.7.1 Dashboard Principale
- **KPI in tempo reale**:
  - Fatturato del mese corrente vs mese precedente
  - Incassi del giorno / settimana / mese
  - Crediti aperti totali
  - Fatture in scadenza nei prossimi 7/30 giorni
  - Insoluti totali
- **Grafici**:
  - Andamento fatturato mensile (ultimi 12 mesi)
  - Ripartizione incassi per metodo di pagamento
  - Top 5 medici per fatturato
  - Top 5 prestazioni per volume

#### 6.7.2 Report Economico per la Direzione
- **Conto economico semplificato**: ricavi, compensi medici, margine struttura
- **Analisi per periodo**: mensile, trimestrale, annuale
- **Confronto anno su anno**
- **Esportazione** in PDF e Excel

#### 6.7.3 Report Fatturato per Medico
- **Fatturato per medico** nel periodo selezionato
- **Numero di prestazioni** per medico
- **Compenso calcolato** vs compenso pagato
- **Trend mensile** per singolo medico

#### 6.7.4 Report Fatturato per Specialità
- **Fatturato aggregato** per specialità medica
- **Volume di prestazioni** per specialità
- **Prezzo medio** per prestazione per specialità

#### 6.7.5 Report Fatturato per Stanza
- **Utilizzo stanze**: ore occupate vs disponibili
- **Fatturato generato** per stanza
- **Affitti incassati** per stanza (modello affitto)

#### 6.7.6 Report Crediti e Insoluti
- **Aging dei crediti** per cliente (paziente/assicurazione/azienda)
- **Storico insoluti** con importi e date
- **Tasso di incasso** per tipologia di pagante

---

## 7. API e Integrazioni Esterne

### 7.1 Fatturazione Elettronica SDI

#### Flusso di Integrazione
```
1. Generazione XML FatturaPA (formato 1.2.2)
2. Validazione schema XML
3. Firma digitale (XAdES o CAdES)
4. Invio al SDI via:
   a. Web Service SOAP (canale diretto Agenzia Entrate)
   b. Intermediario accreditato (es. Aruba, Infocert, TeamSystem)
5. Ricezione ricevuta di consegna
6. Polling stato / ricezione notifica esito
7. Aggiornamento stato fattura nel DB
```

#### Campi Obbligatori FatturaPA
- DatiTrasmissione (IdTrasmittente, ProgressivoInvio, FormatoTrasmissione, CodiceDestinatario)
- CedentePrestatore (dati struttura sanitaria)
- CessionarioCommittente (dati paziente/assicurazione/azienda)
- DatiGeneraliDocumento (TipoDocumento, Data, Numero, ImportoTotaleDocumento)
- DatiBeniServizi (righe con descrizione, quantità, prezzi, IVA)
- DatiPagamento (modalità e termini)

### 7.2 Pagamenti Online (Stripe / Nexi)

- **Link di pagamento** generabile per ogni fattura
- **Webhook** per aggiornamento automatico stato pagamento
- **Riconciliazione automatica** pagamenti online ↔ fatture

### 7.3 Email (Resend)

- **Invio fattura PDF** al paziente/azienda/assicurazione
- **Solleciti di pagamento** automatici
- **Notifiche interne** (scadenze, insoluti, errori SDI)
- **Template email** personalizzabili con logo struttura

---

## 8. Sicurezza e Conformità

### 8.1 Autenticazione e Autorizzazione

#### Ruoli e Permessi

| Ruolo | Anagrafica | Prestazioni | Fatturazione | Incassi | Compensi | Reports |
|-------|-----------|-------------|--------------|---------|----------|---------|
| **Admin** | ✅ Full | ✅ Full | ✅ Full | ✅ Full | ✅ Full | ✅ Full |
| **Segreteria** | ✅ Full | ✅ Full | ✅ Emissione | ✅ Registrazione | ❌ | 📊 Base |
| **Contabile** | 👁️ Read | 👁️ Read | ✅ Full | ✅ Full | ✅ Full | ✅ Full |
| **Direzione** | 👁️ Read | 👁️ Read | 👁️ Read | 👁️ Read | 👁️ Read | ✅ Full |
| **Medico** | 👁️ Propri | 👁️ Proprie | ❌ | ❌ | 👁️ Propri | 📊 Propri |

#### Implementazione
- **NextAuth.js v5** con provider Credentials (email + password)
- **JWT** con refresh token rotation
- **Middleware Next.js** per protezione route
- **RBAC** (Role-Based Access Control) a livello di API e UI
- **Audit log** di tutte le operazioni sensibili

### 8.2 Protezione Dati (GDPR)

- **Dati sanitari = dati sensibili** (art. 9 GDPR): trattamento con misure rafforzate
- **Cifratura at-rest** dei dati sensibili nel DB (Neon DB supporta encryption)
- **Cifratura in-transit**: HTTPS obbligatorio (TLS 1.3)
- **Pseudonimizzazione** dove applicabile
- **Diritto all'oblio**: funzione di anonimizzazione paziente
- **Data retention policy**: configurabile per tipologia di dato
- **Registro dei trattamenti** (art. 30 GDPR)
- **DPA (Data Processing Agreement)** con tutti i fornitori cloud

### 8.3 Sicurezza Applicativa

- **Input validation** con Zod su tutti gli endpoint
- **SQL injection prevention** tramite Drizzle ORM (query parametrizzate)
- **XSS prevention**: sanitizzazione output, CSP headers
- **CSRF protection**: Next.js built-in + token CSRF
- **Rate limiting** sulle API (es. 100 req/min per IP)
- **Audit trail**: log immutabile di tutte le operazioni su fatture e pagamenti

### 8.4 Conformità Fiscale

- **Numerazione fatture**: progressiva, senza salti, non modificabile dopo emissione
- **Conservazione digitale**: 10 anni obbligatori per fatture elettroniche
- **Registro IVA**: generazione automatica registro vendite
- **Esenzione IVA sanitaria**: corretta applicazione art. 10 n.18 DPR 633/72
- **Ritenuta d'acconto**: gestione per medici con partita IVA (se applicabile)

---

## 9. UI/UX e Design System

### 9.1 Principi di Design

- **Chiarezza**: interfaccia pulita, dati finanziari leggibili a colpo d'occhio
- **Efficienza**: operazioni comuni in ≤3 click
- **Feedback immediato**: stati di caricamento, conferme, errori chiari
- **Mobile-responsive**: usabile su tablet per la segreteria

### 9.2 Design System

- **Colori primari**: palette professionale (blu/indaco per azioni, verde per incassi, rosso per insoluti, arancio per scadenze)
- **Tipografia**: Inter (Google Fonts)
- **Componenti**: shadcn/ui come base, personalizzati con TailwindCSS
- **Dark mode**: supportato

### 9.3 Layout Principale

```
┌─────────────────────────────────────────────────────────────┐
│  NAVBAR: Logo | Breadcrumb | Notifiche | Utente             │
├──────────┬──────────────────────────────────────────────────┤
│          │                                                  │
│ SIDEBAR  │  CONTENT AREA                                    │
│          │                                                  │
│ Dashboard│  ┌────────────────────────────────────────────┐  │
│ Anagrafica│  │  Page Header + Actions                    │  │
│ Prestaz. │  ├────────────────────────────────────────────┤  │
│ Fatture  │  │                                            │  │
│ Incassi  │  │  Main Content (Tables / Forms / Charts)    │  │
│ Compensi │  │                                            │  │
│ Scadenz. │  │                                            │  │
│ Reports  │  └────────────────────────────────────────────┘  │
│          │                                                  │
│ Settings │                                                  │
└──────────┴──────────────────────────────────────────────────┘
```

### 9.4 Pagine Chiave

| Pagina | Descrizione |
|--------|-------------|
| **Dashboard** | KPI cards, grafici andamento, scadenze urgenti, azioni rapide |
| **Lista Fatture** | Tabella con filtri avanzati, stati colorati, azioni bulk |
| **Nuova Fattura** | Wizard multi-step: selezione cliente → prestazioni → revisione → emissione |
| **Scheda Paziente** | Timeline prestazioni, saldo, storico pagamenti |
| **Compensi Medici** | Tabella mensile con dettaglio calcolo espandibile |
| **Scadenzario** | Vista calendario + lista con indicatori urgenza |
| **Report Direzionale** | Dashboard con grafici interattivi e export |

---

## 10. Roadmap e Fasi di Sviluppo

### Fase 1 — Foundation (Settimane 1-4)
**Obiettivo**: Setup infrastruttura e moduli core

- [ ] Setup progetto Next.js 15 + TailwindCSS + shadcn/ui
- [ ] Configurazione Neon DB + Drizzle ORM
- [ ] Schema database completo + migrazioni
- [ ] Autenticazione NextAuth.js con ruoli
- [ ] Layout applicazione (sidebar, navbar, routing)
- [ ] Modulo Anagrafica: Pazienti, Medici, Prestazioni, Specialità, Stanze
- [ ] Modulo Anagrafica: Assicurazioni e Aziende Convenzionate

### Fase 2 — Core Business (Settimane 5-8)
**Obiettivo**: Funzionalità operative principali

- [ ] Modulo Prestazioni Erogate (registrazione, lista, stati)
- [ ] Motore di Fatturazione (generazione fatture, numerazione, PDF)
- [ ] Modulo Incassi (registrazione pagamenti, parziali, acconti)
- [ ] Calcolo Compensi Medici (tutti e tre i modelli)
- [ ] Dashboard con KPI principali

### Fase 3 — Compliance & Automation (Settimane 9-12)
**Obiettivo**: Conformità fiscale e automazione

- [ ] Integrazione SDI (fatturazione elettronica)
- [ ] Generazione XML FatturaPA
- [ ] Note di credito
- [ ] Scadenzario con notifiche automatiche
- [ ] Solleciti di pagamento automatici (email)
- [ ] Fatturazione continuativa assicurazioni/aziende

### Fase 4 — Analytics & Polish (Settimane 13-16)
**Obiettivo**: Reportistica avanzata e rifinitura UX

- [ ] Report economico direzionale
- [ ] Report compensi medici mensili
- [ ] Analisi fatturato per medico/specialità/stanza/periodo
- [ ] Aging crediti e report insoluti
- [ ] Import CSV pazienti
- [ ] Riconciliazione bancaria semi-automatica
- [ ] Ottimizzazione performance e UX
- [ ] Testing E2E (Playwright)
- [ ] Documentazione API

### Fase 5 — Advanced (Post-lancio)
**Obiettivo**: Funzionalità avanzate

- [ ] Integrazione pagamenti online (Stripe/Nexi)
- [ ] App mobile (React Native o PWA)
- [ ] Integrazione calendario prenotazioni
- [ ] Multi-struttura (gestione più poliambulatori)
- [ ] API pubblica per integrazioni terze parti

---

## 11. Requisiti Non Funzionali

### 11.1 Performance
- **Tempo di risposta API**: < 200ms per il 95° percentile
- **Caricamento pagina**: < 2 secondi (LCP)
- **Database queries**: ottimizzate con indici su campi di ricerca frequenti
- **Paginazione**: tutte le liste con paginazione server-side (max 50 record/pagina)

### 11.2 Scalabilità
- **Neon DB**: autoscaling serverless, supporta picchi di carico
- **Vercel**: edge network globale, serverless functions
- **Architettura stateless**: nessuno stato server-side, scalabilità orizzontale

### 11.3 Disponibilità
- **Uptime target**: 99.9% (< 9 ore downtime/anno)
- **Backup automatici**: Neon DB con point-in-time recovery
- **Monitoring**: Sentry per error tracking, Vercel Analytics per performance

### 11.4 Usabilità
- **Accessibilità**: WCAG 2.1 AA compliance
- **Browser support**: Chrome, Firefox, Safari, Edge (ultimi 2 major versions)
- **Responsive**: ottimizzato per desktop (1280px+), funzionale su tablet (768px+)

### 11.5 Manutenibilità
- **TypeScript strict mode**: type safety al 100%
- **Test coverage**: > 80% per business logic critica (compensi, fatturazione)
- **Documentazione**: JSDoc per funzioni critiche, README aggiornato
- **Linting**: ESLint + Prettier configurati

---

## 12. Glossario

| Termine | Definizione |
|---------|-------------|
| **SDI** | Sistema di Interscambio — piattaforma dell'Agenzia delle Entrate per la fatturazione elettronica |
| **FatturaPA** | Formato XML standard per la fatturazione elettronica in Italia |
| **Insoluto** | Fattura scaduta e non pagata |
| **Aging** | Classificazione dei crediti per anzianità (giorni di ritardo) |
| **Proforma** | Documento non fiscalmente rilevante, usato come preventivo |
| **Nota di Credito** | Documento che storna totalmente o parzialmente una fattura emessa |
| **Compenso** | Quota spettante al medico per le prestazioni erogate |
| **Affitto Stanza** | Modello in cui il medico paga un canone alla struttura per l'uso dello spazio |
| **Ciclo Attivo** | Insieme delle operazioni di vendita: prestazione → fattura → incasso |
| **Scadenzario** | Registro delle scadenze di pagamento delle fatture emesse |
| **Riconciliazione** | Processo di abbinamento tra movimenti bancari e fatture/pagamenti registrati |
| **Ritenuta d'Acconto** | Trattenuta fiscale applicata ai compensi di professionisti (20% per medici) |
| **Conservazione Digitale** | Obbligo legale di conservare le fatture elettroniche per 10 anni |
| **RBAC** | Role-Based Access Control — sistema di permessi basato sui ruoli utente |
| **GDPR** | General Data Protection Regulation — normativa europea sulla protezione dei dati |

---

## Appendice A — Variabili d'Ambiente

```env
# Database
DATABASE_URL=postgresql://...@neon.tech/clinicyield?sslmode=require

# Auth
NEXTAUTH_SECRET=...
NEXTAUTH_URL=https://clinicyield.vercel.app

# SDI / Fatturazione Elettronica
SDI_PROVIDER=aruba  # o infocert, teamSystem
SDI_API_KEY=...
SDI_API_URL=...
FIRMA_DIGITALE_CERT=...

# Email
RESEND_API_KEY=...
EMAIL_FROM=noreply@clinicyield.it

# Pagamenti (opzionale Fase 5)
STRIPE_SECRET_KEY=...
STRIPE_WEBHOOK_SECRET=...

# Monitoring
SENTRY_DSN=...

# Storage (PDF fatture)
BLOB_READ_WRITE_TOKEN=...  # Vercel Blob
```

## Appendice B — Convenzioni di Codice

- **Naming**: camelCase per variabili/funzioni, PascalCase per componenti/tipi
- **File naming**: kebab-case per file, PascalCase per componenti React
- **Commit messages**: Conventional Commits (feat:, fix:, chore:, docs:)
- **Branch strategy**: main (prod) → develop → feature/xxx
- **PR review**: almeno 1 approvazione prima del merge

## Appendice C — Struttura Numerazione Fatture

```
FT-{ANNO}-{NUMERO_PROGRESSIVO_4_CIFRE}
NC-{ANNO}-{NUMERO_PROGRESSIVO_4_CIFRE}
PF-{ANNO}-{NUMERO_PROGRESSIVO_4_CIFRE}

Esempi:
FT-2026-0001  → Prima fattura del 2026
FT-2026-0042  → 42° fattura del 2026
NC-2026-0003  → Terza nota di credito del 2026
```

---

*Documento preparato per il team di sviluppo ClinicYield.*  
*Ultima revisione: Febbraio 2026*  
*Per domande o chiarimenti, contattare il Product Owner.*
