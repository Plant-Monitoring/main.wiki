# Sistem za spremljanje in analizo svetlobnih razmer za zdravje rastlin

**Načrt projektnega dela in spremljanje razvoja študentskega projekta**

**Mentor:** Marko Bizjak  
**Skupina:** Anastasija Temova, David Boshevski, Damjan Milenković

---

## 1. Vzpostavitev projekta

Za sistematično in učinkovito vodenje projekta smo uporabili orodje Jira, ki omogoča strukturirano upravljanje z opravili, sodelovanje članov ekipe ter sprotno spremljanje napredka. Izbira tega orodja temelji na njegovi široki uporabi v industriji, podpori agilnim metodologijam ter enostavni dostopnosti za manjše projektne skupine. Jira prav tako ne zahteva nove namestitve na določenem spletnem strežniku in je brezplačna za manjše skupine.

Vodja mikroskupine je inicializiral projektno okolje z ustvarjanjem uporabniškega računa. Po uspešni registraciji je v nadzorni plošči povabil preostale člane mikroskupine prek možnosti **Invite a teammate**, kot je prikazano na Sliki 1. Preostali člani so dokončali registracijo in pridobili dostop do projektnega okolja.

![Slika 1: Nadzorna plošča v spletnem orodju Jira — povabilo članov](images/jira_invite.png)

V naslednjem koraku je vodja mikroskupine ustvaril nov projekt z imenom **Sistem za spremljanje in analizo svetlobnih razmer za zdravje rastlin**. Med kreiranjem novega projekta smo izbrali predlogo **Scrum** ter ekipno voden projekt **Team-managed**, ki zagotavlja večjo fleksibilnost pri prilagajanju strukture projekta glede na potrebe ekipe.

Po uspešno ustvarjenem projektu je vodja projekta dodal preostale člane mikroskupine (David Boshevski, Damjan Milenković) in mentorja mikroskupine (Marko Bizjak).

![Slika 2: Pregled nad izvajanjem projekta (Roadmap / Timeline)](images/jira_roadmap.png)

---

## 2. Vloge ter sklopi in cilji projekta

### 2.1 Opredelitev ciljev projekta

Primarni cilj projekta je razvoj integriranega sistema za spremljanje svetlobnih razmer v okolju rastlin ter analiza njihovega vpliva na rast in zdravje rastlin. Sistem mora omogočati:

- zajem svetlobnih podatkov (intenziteta, trajanje, spekter) prek senzorjev STM32,
- shranjevanje in obdelavo zajetih podatkov,
- analizo optimalnih pogojev za rast ter zaznavanje odstopanj,
- vizualizacijo rezultatov za končnega uporabnika prek grafičnega vmesnika,
- napovedovanje rasti in zdravstvenega stanja rastlin s pomočjo modelov strojnega učenja.

Tak sistem ima praktično vrednost predvsem v pametnem kmetijstvu in avtomatiziranih rastlinjakih.

### 2.2 Delovni sklopi (Epics)

Projekt smo razdelili na pet logično ločenih delovnih sklopov. Za vsak delovni sklop je določena odgovorna oseba (Assignee), ki vodi sklop; pri posameznih opravilih sodelujejo tudi drugi člani. Delovni sklopi se postopoma zaključujejo in ne trajajo celotne dobe študentskega projekta, kot je razvidno na Sliki 2.

| Delovni sklop (Epic) | Odgovorna oseba | Opis |
|---|---|---|
| DEV-11 Data Acquisition | David Boshevski | Zajem svetlobnih podatkov prek senzorjev STM32, kalibracija senzorjev, shranjevanje podatkov. |
| DEV-15 Data Analysis | Damjan Milenković | Obdelava podatkov, analiza svetlobnih razmer, zaznavanje odstopanj, analiza višine in zdravja rastlin (v sodelovanju z ostalimi člani). |
| DEV-19 User Interface | Anastasija Temova | Grafični vmesnik za prikaz podatkov, vizualizacija meritev in rezultatov analiz, svetla in temna tema. |
| DEV-23 System Integration | David Boshevski | Integracija komponent, priporočilni sistem, modeli za napoved rasti in barve, zaznavanje zdravja, API in kontejnerizacija (v sodelovanju z ostalimi člani). |
| DEV-27 Finalization | Anastasija Temova | Končno testiranje sistema, priprava diagramov in dokumentacije, učenje modela za zaznavanje zdravja, odpravljanje napak (v sodelovanju z ostalimi člani). |

### 2.3 Opravila (Stories)

Vsak član mikroskupine je za svoje delovne sklope ustvaril nova opravila. Opravila smo ustvarili v roku treh tednov po začetku izvedbe študentskega projekta. Skozi razvoj projekta se opravila sproti dopolnjujejo. Statusi spodaj odražajo trenutno stanje na Jira deski.

#### DEV-11 Data Acquisition

| ID | Opravilo | Status | Odgovorna oseba |
|---|---|---|---|
| DEV-1 | STM32 console application | Done | David Boshevski |
| DEV-12 | STM32 sensor reading | Done | David Boshevski |
| DEV-31 | Data reconstruction | Done | David Boshevski |
| DEV-53 | Bugfix — not parsing last packet | Done | David Boshevski |

#### DEV-15 Data Analysis

| ID | Opravilo | Status | Odgovorna oseba |
|---|---|---|---|
| DEV-16 | Data preprocessing | Done | Damjan Milenković |
| DEV-17 | Light condition analysis | Done | Damjan Milenković |
| DEV-41 | Plant height analysis | Done | David Boshevski |
| DEV-42 | Plant health/color analysis | Done | Anastasija Temova |
| DEV-65 | Minor bug-fix for signal preprocessing | Done | Damjan Milenković |

#### DEV-19 User Interface

| ID | Opravilo | Status | Odgovorna oseba |
|---|---|---|---|
| DEV-20 | Data visualization | Done | Anastasija Temova |
| DEV-21 | UI layout design | Done | Anastasija Temova |
| DEV-22 | Graph implementation | Done | Anastasija Temova |
| DEV-60 | Implement dark/light theme | Done | Anastasija Temova |
| DEV-64 | Recommendation system GUI | Done | Damjan Milenković |

#### DEV-23 System Integration

| ID | Opravilo | Status | Odgovorna oseba |
|---|---|---|---|
| DEV-25 | Recommender system - first version | Done | Damjan Milenković |
| DEV-32 | Growth prediction model - first version | Done | David Boshevski |
| DEV-33 | Color prediction model - first version | Done | David Boshevski |
| DEV-38 | Recommender system - final version | Done | Damjan Milenković |
| DEV-39 | Growth prediction model - final version | Done | David Boshevski |
| DEV-40 | Color prediction model - final version | Done | David Boshevski |
| DEV-43 | Health detection system - first version | Done | Anastasija Temova |
| DEV-44 | Health detection system - final version | Done | Anastasija Temova |
| DEV-48 | FAST API Detection | Done | Anastasija Temova |
| DEV-49 | FAST API Recommendation | Done | Damjan Milenković |
| DEV-50 | FAST API Growth/Color | Done | David Boshevski |
| DEV-51 | Dockerization API | Done | Damjan Milenković |
| DEV-52 | Dockerization GUI | Done | Anastasija Temova |
| DEV-66 | BugFix - CI/CD pipeline failing on every push (deployments to production) | Done | Damjan Milenković |

#### DEV-27 Finalization

| ID | Opravilo | Status | Odgovorna oseba |
|---|---|---|---|
| DEV-28 | Final system testing | Done | David Boshevski |
| DEV-30 | Report results | Done | Damjan Milenković |
| DEV-55 | Project diagrams | Done | Anastasija Temova |
| DEV-56 | Documentation | Done | Anastasija Temova |
| DEV-58 | Code structure cleanup | Done | Anastasija Temova |
| DEV-59 | BugFix — TclError "bad screen distance" when opening Dashboard | Done | Anastasija Temova |
| DEV-62 | Fixing the API for sensor data models | Done | David Boshevski |
| DEV-63 | Detection model untrained — replace with trained EfficientNetB0 CNN | Done | Anastasija Temova |

---

## 3. Izvajanje in vodenje projekta

### 3.1 Pristop Scrum in sprinti

Projekt izvajamo po metodologiji **Scrum**, ki temelji na iterativnem razvoju. Delo je razdeljeno na sprinte, ki trajajo največ en mesec. Sprinti se nastavljajo v zavihku **Backlog** orodja Jira.

| Sprint | Obdobje | Vsebina |
|---|---|---|
| DEV Sprint 0 | 21. marec — 4. april | Data Acquisition, začetek User Interface |
| DEV Sprint 1 | 16. maj — 23. maj | Data Acquisition, Data Analysis, User Interface, začetek System Integration |
| DEV Sprint 2 | 24. maj — 31. maj | System Integration |
| DEV Sprint 3 | 1. junij — 11. junij | System Integration (kontejnerizacija), Finalization |

![Slika 3: Pregled sprintov in opravil v zavihku Backlog](images/jira_backlog.png)

### 3.2 Podopravila (Subtasks)

Opravila (Stories) smo zasnovali dovolj granularno, da je vsako lahko izvedla ena oseba v okviru enega tedna, zato ločenih podopravil (Subtasks) v večini primerov nismo ustvarjali. V skladu z agilnim pristopom smo presodili, da bi dodatna razdelitev v tako majhne enote povečala administrativno breme brez dodane vrednosti. Vsako opravilo je bilo dodeljeno točno eni osebi in je imelo jasno določen obseg dela ter status, kar je omogočalo pregledno sledenje napredku. Pri obsežnejših opravilih (npr. integracijska opravila in opravila tipa Bug) smo delo po potrebi razdelili na ločena opravila ter med njimi vzpostavili vsebinske odvisnosti.

### 3.3 Spremljanje napredka

Napredek projekta spremljamo prek statusov v Jiri:

- **To Do** — opravilo še ni začeto,
- **In Progress** — opravilo se izvaja,
- **Done** — opravilo je zaključeno in dokumentirano.

Člani med razvojem status svojih opravil sproti posodabljajo.

![Slika 4: Primer opravila z vidnim statusom v orodju Jira](images/jira_status.png)

### 3.4 Upravljanje napak (Bug tracking)

V primeru zaznanih napak ustvarimo opravila tipa **Bug**. Primera sta **DEV-53 Bugfix — not parsing last packet** in **DEV-59 BugFix — TclError "bad screen distance"** (oba zaključena). Dokončanih podopravil, opravil in delovnih sklopov ne brišemo — označimo jih kot dokončane.

### 3.5 Komunikacija in koordinacija

Projektna skupina izvaja redne tedenske sestanke, kjer pregledamo napredek, razdelimo naloge ter identificiramo in rešujemo težave. Na sestankih se trenutno aktualna opravila razdelijo med člane glede na njihove trenutne zmožnosti.

---

## 4. Hierarhija delovnih sklopov in opravil

Spodnji diagram prikazuje celotno hierarhijo delovnih sklopov (Epics) in opravil (Stories) v projektu.

```mermaid
flowchart TB
    subgraph G1[" "]
        direction TB
        E1["DATA ACQUISITION"]:::green
        E1 --- A1["DEV-1 STM32 console app"]:::green
        E1 --- A2["DEV-12 STM32 sensor reading"]:::green
        E1 --- A3["DEV-31 Data reconstruction"]:::green
        E1 --- A4["DEV-53 Bugfix: not parsing last packet"]:::green
    end
    subgraph G2[" "]
        direction TB
        E2["DATA ANALYSIS"]:::yellow
        E2 --- B1["DEV-16 Data preprocessing"]:::yellow
        E2 --- B2["DEV-17 Light condition analysis"]:::yellow
        E2 --- B3["DEV-41 Plant height analysis"]:::yellow
        E2 --- B4["DEV-42 Plant health/color analysis"]:::yellow
        E2 --- B5["DEV-65 Signal preprocessing bug-fix"]:::yellow
    end
    subgraph G3[" "]
        direction TB
        E3["USER INTERFACE"]:::lightblue
        E3 --- C1["DEV-20 Data visualization"]:::lightblue
        E3 --- C2["DEV-21 UI layout design"]:::lightblue
        E3 --- C3["DEV-22 Graph implementation"]:::lightblue
        E3 --- C4["DEV-60 Dark/light theme"]:::lightblue
        E3 --- C5["DEV-64 Recommendation system GUI"]:::lightblue
    end
    subgraph G4[" "]
        direction TB
        E4["SYSTEM INTEGRATION"]:::darkblue
        E4 --- D1["DEV-25 Recommender (first)"]:::darkblue
        E4 --- D2["DEV-38 Recommender (final)"]:::darkblue
        E4 --- D3["DEV-32 Growth model (first)"]:::darkblue
        E4 --- D4["DEV-39 Growth model (final)"]:::darkblue
        E4 --- D5["DEV-33 Color model (first)"]:::darkblue
        E4 --- D6["DEV-40 Color model (final)"]:::darkblue
        E4 --- D7["DEV-43 Health detection (first)"]:::darkblue
        E4 --- D8["DEV-44 Health detection (final)"]:::darkblue
        E4 --- D9["DEV-48 FastAPI Detection"]:::darkblue
        E4 --- D10["DEV-49 FastAPI Recommendation"]:::darkblue
        E4 --- D11["DEV-50 FastAPI Growth/Color"]:::darkblue
        E4 --- D12["DEV-51 Dockerization API"]:::darkblue
        E4 --- D13["DEV-52 Dockerization GUI"]:::darkblue
        E4 --- D14["DEV-66 CI/CD pipeline bug-fix"]:::darkblue
    end
    subgraph G5[" "]
        direction TB
        E5["FINALIZATION"]:::red
        E5 --- F1["DEV-28 Final system testing"]:::red
        E5 --- F2["DEV-30 Report results"]:::red
        E5 --- F3["DEV-55 Project diagram"]:::red
        E5 --- F4["DEV-56 Documentation"]:::red
        E5 --- F5["DEV-58 Code structure cleanup"]:::red
        E5 --- F6["DEV-59 TclError bug-fix"]:::red
        E5 --- F7["DEV-62 Fixing the API"]:::red
        E5 --- F8["DEV-63 Detection model (CNN)"]:::red
    end

    G1 ==> G2
    G1 ==> G3
    G2 ==> G4
    G3 ==> G4
    G4 ==> G5

    classDef green     fill:#008a00,stroke:#005700,color:#fff;
    classDef yellow    fill:#e3c800,stroke:#b89c00,color:#000;
    classDef lightblue fill:#1ba1e2,stroke:#006EAF,color:#000;
    classDef darkblue  fill:#0050ef,stroke:#001DBC,color:#fff;
    classDef red       fill:#e51400,stroke:#B20000,color:#fff;
    style G1 fill:none,stroke:none
    style G2 fill:none,stroke:none
    style G3 fill:none,stroke:none
    style G4 fill:none,stroke:none
    style G5 fill:none,stroke:none
```

---

## 5. Povzetek izvedenih del po članih

### Anastasija Temova

Odgovorna za uporabniški vmesnik in zaznavanje zdravja rastlin. Izvedena opravila:

- celoten grafični vmesnik (Tkinter): vizualizacija podatkov, postavitev vmesnika, grafi (DEV-20, DEV-21, DEV-22),
- svetla in temna tema vmesnika (DEV-60),
- analiza zdravja in barve rastlin (DEV-42),
- sistem za zaznavanje zdravja rastlin in njegova integracija (DEV-43, DEV-44),
- učenje modela EfficientNetB0 za zaznavanje zdravja na slikah celotnih rastlin (DEV-63),
- FastAPI vmesnik za zaznavanje (DEV-48),
- kontejnerizacija grafičnega vmesnika (DEV-52),
- diagrami projekta in dokumentacija (DEV-55, DEV-56),
- čiščenje strukture kode in odprava napak (DEV-58, DEV-59).

### David Boshevski

Odgovoren za zajem podatkov in napovedne modele. Izvedena opravila:

- konzolna aplikacija in branje senzorjev na STM32 (DEV-1, DEV-12),
- rekonstrukcija podatkov in odprava napake pri razčlenjevanju (DEV-31, DEV-53),
- analiza višine rastline (DEV-41),
- modela za napoved rasti in barve ter njuna integracija (DEV-32, DEV-33, DEV-39, DEV-40),
- FastAPI vmesnik za napoved rasti in barve (DEV-50),
- popravek API-ja (DEV-62),
- končno testiranje sistema (DEV-28).

### Damjan Milenković

Odgovoren za predobdelavo in analizo podatkov ter priporočilni sistem. Izvedena opravila:

- predobdelava podatkov in analiza svetlobnih razmer (DEV-16, DEV-17),
- odprava napake pri predobdelavi signala (DEV-65),
- priporočilni sistem in njegova integracija (DEV-25, DEV-38),
- grafični vmesnik priporočilnega sistema (DEV-64),
- FastAPI vmesnik za priporočila (DEV-49),
- kontejnerizacija API-ja (DEV-51),
- odprava napake v CI/CD potoku (DEV-66),
- priprava rezultatov poročila (DEV-30).

---

## 6. Zaključek

Z uporabo orodja Jira in agilne metodologije Scrum smo vzpostavili učinkovit sistem vodenja projekta. Strukturiran pristop z uporabo delovnih sklopov in opravil je omogočil postopno gradnjo sistema. Projekt je zaključen: vse ključne funkcionalnosti (zajem podatkov, analiza, grafični vmesnik, napovedni modeli, zaznavanje zdravja in API-ji) so implementirane in integrirane, prav tako pa je zaključen tudi sklop Finalization (končno testiranje, dokumentacija, priprava rezultatov, učenje modela za zaznavanje zdravja in odprava napak). Vsa opravila so označena kot dokončana in niso bila brisana.

Ob zaključku projekta je pripravljen povzetek izvedenih del vsakega člana mikroskupine (poglavje 5).

---

*Zadnja posodobitev: junij 2026*