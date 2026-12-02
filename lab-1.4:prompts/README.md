# 1.4. Vienas DI agentas lietuviškų atsiliepimų aspektų sentimentų analizei

## 1. Sistemos koncepcija

Magistro darbo tema – aspektų sentimentų analizė lietuviškuose tekstuose. Šiame laboratoriniame darbe sistema konceptualizuojama kaip vienas DI agentas, kuris gauna lietuvišką atsiliepimą X, interpretuoja jo turinį ir grąžina struktūruotą rezultatą y.

Agentas atlieka visą analizę pagal vieną užklausą vienam generatyviniam kalbos modeliui. Duomenų supratimas, kontekstinis vertinimas, aspektų bei sentimentų nustatymas ir išvesties generavimas yra to paties agento loginiai etapai. Atskiri specializuoti agentai nenaudojami. 1.3 darbe siūlomas taikymas – „Wolt“ restoranų partnerių atsiliepimų analizė; šie promptai yra savarankiško prototipo specifikacija.

**Agento paskirtis:** padėti analitikui suprasti, apie kuriuos aspektus atsiliepime išreiškiama teigiama, neigiama ar neutrali nuomonė.

**Įvestis X:** vienas lietuviškas atsiliepimo tekstas.

**Išvestis y:** JSON sąrašas, kurio kiekvienas įrašas turi `aspect`, `sentiment` ir `evidence` laukus, kaip 1.2 darbe. Modelio sugeneruotą rezultatą tiksliau žymime `y_hat`, o žinomas, rankiniu būdu priskirtas etiketes – `y`.

## 2. End-to-end eiga viename agente

| Etapas | Ką atlieka agentas |
| --- | --- |
| Duomenų supratimas (data understanding) | Perskaito X, supranta lietuvišką tekstą ir nustato, apie ką jame kalbama. |
| Kontekstinis vertinimas (reasoning) | Atsižvelgia į neiginius ir jungtukus, susieja vertinimą su konkrečiu aspektu, atrenka tekstinį pagrindimą. |
| Prognozė (inference) | Nustato aspektus ir kiekvienam priskiria sentimentą. |
| Išvesties generavimas (output generation) | Sugeneruoja reikalaujamos struktūros JSON sąrašą su tiksliomis teksto ištraukomis. |

Šie etapai konceptualūs ir gali persidengti vieno modelio kvietimo metu. Agentas neprašomas pateikti vidinio samprotavimo išklotinės. Lauke `evidence` grąžinamos tik įvesties teksto ištraukos, leidžiančios analitikui patikrinti sprendimo pagrindą.

```mermaid
flowchart TD
    X["Įvestis X: lietuviškas atsiliepimas"] --> A
    subgraph Agentas["Vienas DI agentas / vienas modelio kvietimas"]
        A["Duomenų supratimas"] --> B["Kontekstinis vertinimas"]
        B --> C["Aspektų ir sentimentų prognozė"]
        C --> D["JSON išvesties generavimas"]
    end
    D --> Y["Rezultatas y_hat"]
```

Būsimoje realizacijoje programa perduos agentui užklausą ir patikrins jo atsakymo formatą. Programinis tikrinimas ir išsaugojimas nėra papildomi DI agentai. 1.5 darbe numatoma šį sprendimą vykdyti Google Colab per Gemini API.

## 3. Prompt 1 – zero-shot

**Failas:** [01-zero-shot.txt](01-zero-shot.txt).

Agentui pateikiama užduotis, išvesties taisyklės ir vienas naujas X. Nė vienas žinomas (X, y) pavyzdys nepateikiamas.

**Naujas X:** „Sriuba gardi, tačiau kainos per aukštos. Meniu yra desertų.“

Šio teksto nėra 1.2 pavyzdžių rinkinyje. Jame yra teigiamas maisto vertinimas, neigiamas kainų vertinimas ir neutralus meniu fakto paminėjimas. Etiketės aprašytos čia paaiškinimui, tačiau neįtrauktos prie naujo X pačiame prompte.

## 4. Prompt 2 – few-shot

**Failas:** [02-few-shot.txt](02-few-shot.txt).

Naudojamos tos pačios instrukcijos ir tas pats naujas X, tačiau prieš jį pateikiamos keturios žinomos (X, y) poros iš [1.2 pavyzdžių rinkinio](../data/examples.json): `ex01`, `ex02`, `ex04` ir `ex06`.

| Pavyzdys iš 1.2 | Ką demonstruoja |
| --- | --- |
| ex01 | Du aspektus su skirtingais sentimentais viename tekste. |
| ex02 | Normalizuotus kainos ir porcijos dydžio aspektus. |
| ex04 | Neutralų meniu fakto paminėjimą. |
| ex06 | Neigiamą maisto vertinimą, išsaugant neiginį. |

Pavyzdžiai yra sintetiniai ir rankiniu būdu pažymėti, kaip aprašyta 1.2 darbe. Tai few-shot kontekstas, o ne nepriklausomas testavimo rinkinys. Modelio svoriai šiuo būdu nekeičiami.

## 5. Laukiamos išvesties pavyzdys

[expected-output.json](expected-output.json) pateikia rankiniu būdu parengtą orientacinę naujo X išvestį. Ji nepateikiama agentui nė vienoje užklausoje, kad neatskleistų atsakymo.

```json
[
  {"aspect": "maistas", "sentiment": "teigiamas", "evidence": "Sriuba gardi"},
  {"aspect": "kaina", "sentiment": "neigiamas", "evidence": "kainos per aukštos"},
  {"aspect": "meniu", "sentiment": "neutralus", "evidence": "Meniu yra desertų"}
]
```

Šiame pakete parengta agento koncepcija ir du promptai.
