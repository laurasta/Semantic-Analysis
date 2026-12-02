# 1.2. Aspektų sentimentų analizė lietuviškuose tekstuose: end-to-end sprendimas

## 1. Projekto tikslas

Projektuojama sistema analizuoja lietuviškus klientų atsiliepimus, nustato juose minimus aspektus ir kiekvieno aspekto sentimentą: teigiamą, neigiamą arba neutralų. Bendras viso teksto įvertinimas gali paslėpti skirtingas nuomones, todėl rezultatas pateikiamas kiekvienam aspektui atskirai.

Pavyzdžiui, atsiliepime „Maistas skanus, bet aptarnavimas lėtas“ apie maistą išreiškiamas teigiamas sentimentas, o apie aptarnavimą – neigiamas.

Šiame darbe aprašomas preliminarus sprendimas. Pateikti pavyzdžiai yra rankiniu būdu sukurti iliustraciniai duomenys, o ne atlikto modelio eksperimento rezultatai. Restoranų atsiliepimai pasirinkti kaip aiškus demonstracinis domenas.

## 2. Įvestis X ir išvestis y

**X** – vienas lietuviškas atsiliepimas, pateiktas kaip tekstinė eilutė.

**y** – tekste nustatytų aspektų ir jiems priskirtų sentimentų sąrašas. Kiekvieną įrašą sudaro:

- `aspect` – normalizuotas aspekto pavadinimas;
- `sentiment` – `teigiamas`, `neigiamas` arba `neutralus`;
- `evidence` – tiksli įvesties teksto ištrauka, pagrindžianti priskirtą sentimentą.

`evidence` leidžia patikrinti, kuriais teksto žodžiais pagrįstas rezultatas. Tai nėra modelio vidinio samprotavimo išklotinė.

```json
{
  "X": "Maistas skanus, bet aptarnavimas lėtas.",
  "y": [
    {"aspect": "maistas", "sentiment": "teigiamas", "evidence": "Maistas skanus"},
    {"aspect": "aptarnavimas", "sentiment": "neigiamas", "evidence": "aptarnavimas lėtas"}
  ]
}
```

Daugiau pavyzdžių ir jų žymėjimo taisyklės pateikti [data kataloge](../data/README.md). Žinomos etiketės žymimos `y`, o modelio prognozė – `y_hat`. Šios reikšmės atskiriamos vertinant sistemos kokybę.

## 3. Sprendimas nuo įvesties iki rezultato

| Etapas | Veiksmas | Rezultatas |
| --- | --- | --- |
| 1. Duomenų gavimas | Naudotojas įveda lietuvišką atsiliepimą arba įkelia atsiliepimų failą. | Pradinis tekstas X. |
| 2. Paruošimas | Patikrinama, ar tekstas netuščias, sutvarkomi pertekliniai tarpai, išsaugomos lietuviškos raidės, skyryba ir neiginiai. | Analizei paruoštas tekstas. |
| 3. DI analizė | Modelis nustato aptariamus aspektus ir kiekvienam jų priskiria sentimentą pagal kontekstą. | Aspektų, sentimentų ir pagrindžiančių ištraukų prognozė. |
| 4. Rezultato patikra | Tikrinama JSON struktūra, leistinos sentimentų reikšmės ir ar kiekviena ištrauka yra pradiniame tekste. | Struktūriškai tinkamas rezultatas arba klaidos pranešimas. |
| 5. Pateikimas | Rezultatas parodomas lentele ir gali būti išsaugomas JSON formatu. | Naudotojui pateikta išvestis y_hat. |

Prototipe numatoma išbandyti generatyvinį kalbos modelį su aiškia užduoties instrukcija ir vėliau palyginti zero-shot bei few-shot užklausas.

### Pavyzdinis visas procesas

1. Naudotojas įveda: „Maistas skanus, bet aptarnavimas lėtas.“
2. Sistema patikrina tekstą ir paruošia užklausą modeliui.
3. Modelis nustato du aspektus: maistą ir aptarnavimą.
4. Pagal „skanus“ maistui priskiriamas teigiamas sentimentas, pagal „lėtas“ aptarnavimui – neigiamas.
5. Sistema patikrina atsakymo formatą ir pateikia rezultatą:

| Aspektas | Sentimentas | Pagrindžianti ištrauka |
| --- | --- | --- |
| maistas | teigiamas | Maistas skanus |
| aptarnavimas | neigiamas | aptarnavimas lėtas |

Tai iliustracinė tikėtina išvestis.

### Numatomos kokybės vertinimo priemonės

Prognozės bus lyginamos su rankiniu būdu patikrintomis etiketėmis atskirame testavimo rinkinyje. Aspektų nustatymui numatoma vertinti precision, recall ir F1, o sentimentų klasifikavimui – macro-F1. Prieš vertinimą reikės apibrėžti aspektų atitikimo taisykles ir atskirti aspektų nustatymo kokybę nuo sentimentų klasifikavimo kokybės. Testavimo pavyzdžiai neturi būti naudojami kaip few-shot arba paieškos kontekstas.

## 4. Pirmojo Colab dokumento paaiškinimas

**Pavadinimas:** `Demo_video_multimodal_extraction.ipynb`.

[Dėstytojo Colab dokumentas](https://colab.research.google.com/drive/1P1oWHEfyRYKXRvroefokW6-71tSHC4Ng).

Dokumentas demonstruoja vaizdo įrašų paruošimo procesą, kurio metu iš vienos įvesties išgaunami keli duomenų tipai.

1. Atsisiunčiamas vaizdo įrašų duomenų rinkinys iš Kaggle ir paruošiamas vietinis katalogas.
2. Naudojant `MoviePy`, iš kiekvieno MP4 įrašo išgaunamas garsas ir išsaugomas MP3 formatu.
3. Įdiegiama `openai-whisper` biblioteka.
4. Įkeliamas Whisper `medium` modelis, garsas transkribuojamas ir tekstas išsaugomas UTF-8 TXT failuose.
5. Iš kiekvieno įrašo paimamas vidurinis kadras, apskaičiuojant laiką kaip `video.duration / 2.0`. Kadras išsaugomas JPG formatu.
6. Prijungiamas Google Drive. Tekstai ir kadrai supakuojami į atskirus `text-data.zip` ir `frame-data.zip` archyvus bei išsaugomi Drive. Išgautas garsas paliekamas vietiniame kataloge; baigiamoji archyvavimo funkcija jo nearchyvuoja.

**Įvestis:** vaizdo įrašai. **Išvestys:** garso failai, transkripcijos ir viduriniai kadrai; į Drive išsaugomi tekstų ir kadrų archyvai.

**Kur naudojamas DI?** Whisper modelis atlieka kalbos atpažinimą. Garso ir kadro išskyrimas bei ZIP archyvavimas yra įprastos duomenų apdorojimo operacijos. Šis dokumentas pats neatlieka aspektų sentimentų analizės.

**Ryšys su mano projektu:** perimama nuoseklaus duomenų paruošimo ir rezultatų išsaugojimo logika. Mano pagrindinė įvestis yra tekstas, todėl garso ir kadrų išskyrimas nereikalingas. Jei ateityje būtų analizuojami sakytiniai atsiliepimai, Whisper transkripcija galėtų būti papildomas etapas prieš teksto analizę.

## 5. Antrojo Colab dokumento paaiškinimas

**Pavadinimas:** `Demo_image_description_generation`.

[Dėstytojo Colab dokumentas](https://colab.research.google.com/drive/15r2XMoSW-xx3WPewuuZK3zUkfzGJBMF4).

Dokumentas tęsia pirmojo dokumento procesą: išgautus kadrus paverčia tekstiniais aprašymais.

1. Paruošiamos priklausomybės ir API prieiga. Dokumento įžangoje nurodoma API raktą laikyti Colab Secrets, pavadinimu `GOOGLE_API_KEY`.
2. Iš Google Drive paimamas `frame-data.zip` ir išskleidžiamas į `/content/frame-data/`.
3. Sukuriamas `google.genai` klientas. Analizės kodo langelyje parinktas modelis `gemma-3-27b-it`.
4. Kiekvienas paveikslėlis perskaitomas baitais. Modeliui pateikiamas paveikslėlis ir instrukcija „Please describe what is in this image.“
5. Atsakymas gaunamas dalimis naudojant `generate_content_stream`; tekstinės dalys sujungiamos į vieną aprašymą.
6. Kiekvienas aprašymas išsaugomas atskirame TXT faile. Jei API kvietimas sukelia klaidą, ji išvedama, o ciklas pereina prie kito paveikslėlio.
7. Aprašymai supakuojami į `image-descriptions.zip` ir išsaugomi Google Drive.

**Įvestis:** kadro vaizdas ir tekstinė instrukcija. **Išvestis:** modelio sugeneruotas tekstinis kadro aprašymas.

**Kur naudojamas DI?** Generatyvinis modelis interpretuoja vaizdą ir sukuria jo aprašymą. Duomenų išskleidimas ir archyvavimas nėra DI etapai.

**Ryšys su mano projektu:** galima taikyti tą pačią schemą „duomenys + instrukcija → modelis → struktūruotas rezultatas“. Vietoje paveikslėlio pateikčiau lietuvišką atsiliepimą, o vietoje laisvos formos aprašymo prašyčiau aspektų ir sentimentų JSON. Mano 1.5 darbe rakto pavadinimas bus `GEMINI_KEY`, kaip reikalaujama užduotyje.

**Dokumentų ryšys:** pirmasis paruošia `frame-data.zip`, kurį naudoja antrasis. Jie demonstruoja duomenų paruošimą ir generavimą, tačiau nėra mano sentimentų analizės modelio mokymo ar vertinimo realizacija. Paaiškinimas parengtas peržiūrėjus kodą ir išsaugotas išvestis; dokumentai iš naujo nebuvo vykdyti.

## 6. Preliminarus proceso modelis

Žemiau pateikta schema skirta procesui paaiškinti. Pagal užduoties reikalavimą ją reikia perpiešti ranka, nufotografuoti ir įkelti į šį katalogą kaip `process-hand-drawn.jpg`.

![Proceso modelis](2026-12-02-133918.png)

Aspektų nustatymas ir sentimentų priskyrimas yra loginiai analizės etapai; generatyviniam modeliui juos galima pavesti viena API užklausa. Rankinėje schemoje šiuos du blokus pažymėsiu kaip DI naudojimo vietą. Po schema pateiksiu vieną X ir atitinkamo y pavyzdį.

## 7. Išvada

Numatytas end-to-end sprendimas priima lietuvišką tekstą ir pateikia atskirų aspektų sentimentus. DI naudojamas kontekstui interpretuoti, aspektams nustatyti ir sentimentams priskirti. Abu Colab pavyzdžiai parodo, kaip sujungti duomenų gavimą, paruošimą, DI apdorojimą ir rezultatų išsaugojimą į bendrą procesą. Šiame etape parengtas sprendimo aprašas ir iliustraciniai duomenys; modelio realizacija bei eksperimentinis vertinimas bus atliekami vėliau.
