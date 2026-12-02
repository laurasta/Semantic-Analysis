# 1.3. Generatyvinio DI integracija į aspektų sentimentų analizės sistemą

## 1. Pasirinkta įmonė ir taikymo pagrindimas

**Pasirinkta įmonė – „Wolt“, taikymo kontekstas – jos Lietuvos rinkos restoranų partnerių atsiliepimų analizė.**

Oficialiame „Wolt“ Lietuvos partneriams skirtame puslapyje nurodoma, kad klientai gali palikti skaitinį įvertinimą ir rašytinį atsiliepimą, o partneriai atsiliepimus peržiūri „Merchant Portal“. Taip pat rekomenduojama ieškoti pasikartojančių skundų ir atsiliepimų apie konkrečius elementus [1].

Mano siūlomas taikymas – papildomas lietuviškų atsiliepimų aspektų sentimentų analizės modulis. Jis būtų naudingas atskiriant, ką klientas vertina teigiamai ir ką neigiamai. Pavyzdžiui, viename atsiliepime maistas gali būti vertinamas teigiamai, o užsakymo tikslumas – neigiamai.

| Pasirinkimo kriterijus | Ryšys su mano projektu |
| --- | --- |
| Tekstiniai atsiliepimai | Sistemos įvestis X yra atsiliepimo tekstas. |
| Lietuviškos rinkos taikymas | Magistro darbo tema susijusi su lietuviškų tekstų analize. |
| Atskiros patirties sritys | Galima analizuoti maistą, kainą, porcijos dydį, pakuotę ir užsakymo tikslumą. |
| Nauda partneriams | Analitikas galėtų greičiau pastebėti, apie kuriuos aspektus išreiškiamos neigiamos nuomonės. Tai numatoma nauda, dar nepatikrinta eksperimentu. |

„Wolt“ pasirinkta kaip tinkamas demonstracinis taikymo atvejis pagal šiuos kriterijus; išsamus rinkos įmonių palyginimas neatliktas. Šis darbas neaprašo esamos „Wolt“ vidinės architektūros ir nepatvirtina bendradarbiavimo su įmone. Integracija yra konceptuali. Prototipe būtų naudojami sintetiniai arba teisėtai gauti duomenys, įvedami rankiniu būdu ar importuojami iš failo. Prieiga prie „Wolt“ atsiliepimų API nėra numanoma.

## 2. Kuriamas produktas ir jo įvestis bei išvestis

**Produktas:** lietuviškų atsiliepimų analizės modulis restoranų analitikams. Tai 1.2 darbe aprašyto sprendimo taikymas įmonės kontekste.

**X:** vienas lietuviškas atsiliepimas.

**y_hat:** generatyvinio modelio prognozuotas aspektų, sentimentų ir pagrindžiančių teksto ištraukų sąrašas. Žymėjimas `y_hat` atskiria prognozę nuo rankiniu būdu priskirtos žinomos etiketės `y`.

Iliustracinis pavyzdys:

```json
{
  "X": "Maistas skanus, bet trūko vieno patiekalo.",
  "y_hat": [
    {"aspect": "maistas", "sentiment": "teigiamas", "evidence": "Maistas skanus"},
    {"aspect": "užsakymo tikslumas", "sentiment": "neigiamas", "evidence": "trūko vieno patiekalo"}
  ]
}
```

Tai numatomos išvesties pavyzdys. Išvesties įrašų struktūra sutampa su 1.2 pavyzdžiais; įmonės kontekstui pridėtas aspektas „užsakymo tikslumas“.

## 3. Kaip integruojamas GAI

GAI (Generative Artificial Intelligence) – generatyvinis dirbtinis intelektas. Šiame sprendime numatomas per Gemini API pasiekiamas generatyvinis kalbos modelis.

1. Analitikas pateikia atsiliepimą.
2. Sistema patikrina įvestį ir paruošia tekstą.
3. Užklausos formavimo komponentas prideda užduoties instrukciją, sentimentų žymes ir reikalaujamą JSON struktūrą.
4. GAI API klientas perduoda užklausą modeliui.
5. Modelis nustato aspektus, priskiria sentimentus ir sugeneruoja JSON su pagrindžiančiomis ištraukomis.
6. Sistema patikrina JSON schemą, sentimentų reikšmes ir ištraukų buvimą pradiniame tekste.
7. Tinkamos struktūros rezultatas išsaugomas ir pateikiamas analitikui. Įvesties, API arba formato klaidos atveju pateikiamas klaidos pranešimas.

**GAI funkcija:** pagal teksto kontekstą generuoti struktūruotą aspektų sentimentų analizę. Tai nėra vien teigiamų ir neigiamų žodžių paieška. Įvesties tikrinimas, JSON tikrinimas, saugojimas ir lentelės atvaizdavimas yra įprastos programos funkcijos.

Aspektų nustatymas ir sentimentų priskyrimas gali būti atliekami viena modelio užklausa. Šiame etape modelis papildomai nemokomas; planuojama taikyti prompt engineering. Formato patikra neįrodo, kad modelio vertinimas teisingas – tam reikės atskiro vertinimo su žinomomis etiketėmis.

## 4. UML diagramos

Diagramos parengtos PlantUML kalba, jų projektavimui ir kodo rengimui naudotas LLM – ChatGPT. Visos diagramos rodo siūlomą sistemą.

### 4.1. Panaudojimo atvejų diagrama

Parodo, ką su sistema daro restorano analitikas ir kokią funkciją atlieka išorinė GAI paslauga. Aspektų ir sentimentų JSON generavimas įtrauktas į atsiliepimo analizę naudojant `include` ryšį.

![Panaudojimo atvejų diagrama](diagrams/01-use-cases.svg)

[PlantUML kodas](diagrams/01-use-cases.puml)

### 4.2. Komponentų diagrama

Parodo sistemos dalis ir priklausomybes. Gemini API pateikta už siūlomo modulio ribų, nes tai išorinė paslauga. API klientas atskiria programos logiką nuo modelio tiekėjo sąsajos. Rodyklės žymi komponentų naudojimą; išsamų pranešimų eiliškumą pateikia sekos diagrama.

![Komponentų diagrama](diagrams/02-components.svg)

[PlantUML kodas](diagrams/02-components.puml)

### 4.3. Sekos diagrama

Parodo vieno atsiliepimo kelią: įvestis, patikra, užklausos formavimas, GAI kvietimas, atsakymo tikrinimas, saugojimas ir rezultato pateikimas. `alt` šakos atskiria netinkamos įvesties, API klaidos ir netinkamos atsakymo struktūros atvejus.

![Sekos diagrama](diagrams/03-sequence.svg)

[PlantUML kodas](diagrams/03-sequence.puml)

## 5. LLM panaudojimas rengiant diagramas

**Naudotas LLM:** ChatGPT.

Toliau pateiktas užklausos pavyzdys apibendrina diagramoms rengti naudotą specifikaciją:

> Sukurk tris UML diagramas PlantUML kalba lietuviškų atsiliepimų aspektų sentimentų analizės sistemai: panaudojimo atvejų, komponentų ir sekos. Taikymo įmonė – Wolt, tačiau integraciją rodyk kaip siūlomą modulį. Analitikas pateikia tekstą X, sistema paruošia instrukciją, kviečia išorinį generatyvinį modelį per Gemini API ir gauna aspektų, sentimentų bei teksto ištraukų JSON. Įtrauk atsakymo tikrinimą, rezultatų saugojimą ir klaidų scenarijus. Atskirai parodyk, kuri funkcija atliekama GAI.

LLM padėjo pasiūlyti komponentus ir parengti PlantUML tekstą. Diagramose išlaikytas bendras X ir išvesties formatas, modelis atskirtas nuo vietinių komponentų, o klaidų šakos pateiktos sekos diagramoje. Šis projektavimas nepakeičia būsimo sistemos realizavimo ir eksperimentinio vertinimo.

## 6. Išvada

„Wolt“ restoranų partnerių atsiliepimų analizė yra tinkamas siūlomo sprendimo taikymo atvejis, nes teksto analizę galima susieti su konkrečiais klientų patirties aspektais. UML diagramos parodo naudotojo funkcijas, architektūros komponentus ir GAI kvietimo eigą. Generatyvinis modelis naudojamas aspektams ir sentimentams nustatyti bei struktūruotai išvesčiai generuoti. Galutinį rezultatą peržiūri analitikas.
