# 1.2. Iliustraciniai (X, y) pavyzdžiai

Tema: aspektų sentimentų analizė lietuviškuose tekstuose. Demonstracinis domenas – restoranų atsiliepimai.

**Duomenų kilmė:** šiam laboratoriniam darbui rankiniu būdu sukurti sintetiniai pavyzdžiai. Jie nėra paimti iš tikrų klientų atsiliepimų ar mokslinio duomenų rinkinio ir nėra modelio prognozės. Tai numatomos įvesties ir išvesties formato demonstracija.

- `X` – atsiliepimo tekstas.
- `y` – žinomų, rankiniu būdu priskirtų aspektų, sentimentų ir pagrindžiančių ištraukų sąrašas.
- `y_hat` – būsima modelio prognozė, kurios šiame faile nėra.

| ID | X | Tikėtinos y žymės |
| --- | --- | --- |
| ex01 | Maistas skanus, bet aptarnavimas lėtas. | maistas: teigiamas; aptarnavimas: neigiamas |
| ex02 | Kainos per didelės, tačiau porcijos dosnios. | kaina: neigiamas; porcijos dydis: teigiamas |
| ex03 | Darbuotojai mandagūs ir paslaugūs. | aptarnavimas: teigiamas |
| ex04 | Meniu yra vegetariškų patiekalų. | meniu: neutralus |
| ex05 | Aplinka jauki, bet muzika per garsi. | aplinka: teigiamas; muzika: neigiamas |
| ex06 | Maistas visai neskanus. | maistas: neigiamas |
| ex07 | Nieko apie tai pasakyti negaliu. | Tuščias sąrašas: aiškaus aspekto nėra. |

Visi struktūruoti pavyzdžiai yra [examples.json](examples.json).

## Žymėjimo taisyklės

1. Žymimas tik tekste pagrįstas aspektas. Nenumatomi neminimi aspektai.
2. Aspektai normalizuojami: „darbuotojai mandagūs“ priskiriama aspektui `aptarnavimas`, „kainos“ – `kaina`.
3. Leidžiami sentimentai: `teigiamas`, `neigiamas`, `neutralus`.
4. Neutralus sentimentas reiškia faktinį aspekto paminėjimą be aiškaus teigiamo ar neigiamo vertinimo. Jis nenaudojamas modelio neapibrėžtumui žymėti.
5. Neiginiai išsaugomi: „neskanus“ išreiškia neigiamą sentimentą.
6. Vienas atsiliepimas gali turėti kelis aspektus su skirtingais sentimentais.
7. `evidence` turi būti tiksli X teksto ištrauka. Jei aiškaus aspekto nėra, `y` yra tuščias sąrašas.

[Grįžti į 1.2 aprašą](../lab-1.2/README.md).
