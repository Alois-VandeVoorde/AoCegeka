# --- Day 3: De Debugpoort van de Supercomputer ---

## --- Part One ---

Eindelijk binnen! Met de juiste zescijferige code zwaait de deur van de serverruimte open. Voor de juniors staat de indrukwekkende **AI-supercomputer** van Cegeka — stil, donker, en duidelijk nog steeds buiten strijd. Alleen één klein diagnostic-lampje knippert zenuwachtig naast een open datapoort op de behuizing.

Hoewel de poort allesbehalve standaard is, slagen de juniors er met een paar paperclips, wat ducttape en een geleende USB-adapter toch in om hun laptop aan te sluiten. Zodra de verbinding tot stand komt, spuwt de supercomputer een lange reeks getallen uit (je puzzelinput).

De output blijkt versleuteld te zijn met het **eXchange-Masking Addition System (XMAS)** — een verouderd protocol dat de supercomputer gebruikt voor zijn interne foutmeldingen, en dat gelukkig een bekende zwakke plek heeft.

XMAS begint met het doorsturen van een **preamble** van **25 getallen**. Daarna moet elk volgend getal dat je ontvangt gelijk zijn aan de **som van twee verschillende getallen uit de 25 onmiddellijk voorafgaande getallen**. De twee getallen in het paar moeten verschillende waarden hebben, en er kunnen meerdere geldige paren bestaan.

Stel bijvoorbeeld dat de preamble bestaat uit de getallen `1` tot en met `25` in een willekeurige volgorde. Om geldig te zijn, moet het volgende getal de som zijn van twee van die getallen:

- `26` is een **geldig** volgend getal, want het kan gevormd worden door `1 + 25` (of andere paren, zoals `2 + 24`).
- `49` is een **geldig** volgend getal, want het is de som van `24 + 25`.
- `100` is **niet** geldig; geen twee van de vorige 25 getallen tellen op tot `100`.
- `50` is ook **niet** geldig; hoewel `25` in de vorige 25 getallen voorkomt, moeten de twee getallen in het paar verschillend zijn.

Stel dat het 26ste getal `45` is, en dat het allereerste getal (dat nu uit het venster van 25 valt) `20` was. Voor het volgende getal moet er dus een paar bestaan binnen `1`–`19`, `21`–`25`, of `45` dat er samen toe optelt:

- `26` blijft een **geldig** volgend getal, omdat `1` en `25` nog steeds binnen de vorige 25 getallen vallen.
- `65` is **niet** geldig, omdat geen twee beschikbare getallen samen `65` vormen.
- `64` en `66` zijn allebei **geldig**, als resultaat van respectievelijk `19 + 45` en `21 + 45`.

Hier is een groter voorbeeld dat alleen naar de vorige **5** getallen kijkt (en dus een preamble van lengte `5` heeft):

```text
35
20
15
25
47
40
62
55
65
95
102
117
150
182
127
219
299
277
309
576
```

In dit voorbeeld is na de preamble van 5 getallen bijna elk getal de som van twee van de 5 voorafgaande getallen; het enige getal dat deze regel doorbreekt is **`127`**.

Om de eerste aanwijzing uit de logs van de supercomputer te halen, moeten de juniors het **eerste getal** in de lijst (na de preamble van 25 getallen) vinden dat **niet** de som is van twee verschillende getallen uit de 25 getallen ervoor.

**Wat is het eerste getal in de datastroom dat deze eigenschap niet heeft?**

---

## --- Part Two ---

De juniors hebben het afwijkende getal gevonden, maar de debugconsole van de supercomputer blijft vergrendeld. Om de XMAS-versleuteling definitief te kraken en de echte foutmelding zichtbaar te maken, moeten ze nu het ongeldige getal uit Part One gebruiken.

De laatste stap is het vinden van een **aaneengesloten reeks van minstens twee getallen** in je puzzelinput die samen optellen tot het ongeldige getal uit Part One.

Bekijk opnieuw het voorbeeld van hierboven:

```text
35
20
15
25
47
40
62
55
65
95
102
117
150
182
127
219
299
277
309
576
```

In deze lijst leveren alle opeenvolgende getallen van `15` tot en met `40` (`15 + 25 + 47 + 40`) samen precies het ongeldige getal uit Part One op: `127`. (In de echte datastroom van de supercomputer kan die aaneengesloten reeks natuurlijk een stuk langer zijn.)

Om de **versleutelingszwakte** (en daarmee de ontgrendelcode van de debugconsole) te vinden, tel je het **kleinste** en het **grootste** getal uit deze aaneengesloten reeks bij elkaar op. In het voorbeeld zijn dat `15` en `47`, wat **`62`** oplevert.

**Wat is de versleutelingszwakte in de XMAS-versleutelde datastroom van de supercomputer?**
