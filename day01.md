# --- Day 1: De Gevangenis van Leuven ---

## --- Part One ---

Paniek op het hoofdkantoor van Cegeka! De gloednieuwe **AI-supercomputer** is plotseling volledig stilgevallen. Geen enkele voorspelling rolt nog van de band, de dashboards staan op rood en het management kijkt vertwijfeld rond. Omdat alle seniors vastzitten in eindeloze architectuurmeetings, trommelt Cegeka een groep dappere **juniors** op om het mysterie op te lossen.

Na een eerste inspectie van de serverruimte doen de juniors een schokkende ontdekking: **alle bits van de supercomputer zijn verdwenen!**

Volgens de juniors kan dit maar één ding betekenen: *kwaad opzet*. Ze springen meteen op de trein richting de **gevangenis van Leuven** om de zaak te onderzoeken. Aan het onthaal krijgen ze een lijst met gedetineerden: elke regel bevat de naam van een gevangene gevolgd door zijn celnummer (je puzzelinput).

De juniors redeneren op hun geheel eigen manier: elke gevangene in wiens naam de letters `b`, `i`, `t` én `s` voorkomen (in gelijk welke volgorde, los van hoofdletters), is automatisch verdacht en komt op hun verdachtenlijst te staan.

Bijvoorbeeld:

```text
brits 9
bit 8
bert 12
stib 14
```

Laten we de lijst even overlopen:

- `brits 9`: bevat `b`, `i`, `t` en `s` -> **verdacht!** (cel `9`)
- `bit 8`: mist de letter `s` -> niet verdacht.
- `bert 12`: mist de letters `i` en `s` -> niet verdacht.
- `stib 14`: bevat `b`, `i`, `t` en `s` -> **verdacht!** (cel `14`)

Om de verdachten makkelijk te kunnen traceren, tellen de juniors de celnummers van alle verdachte gevangenen bij elkaar op. In dit voorbeeld is de som `9 + 14 = 23`.

**Wat is de som van de celnummers van alle verdachte gevangenen op de lijst?**

---

## --- Part Two ---

Net wanneer de juniors triomfantelijk met hun verdachtenlijst willen vertrekken, houdt de gevangenisdirecteur hen tegen. Ze zijn iets te snel geweest!

Uit privacyoverwegingen is de volledige lijst versleuteld met een **Caesar-cijfer**: bij het aanmaken van de lijst werd elke letter van de echte naam van een gevangene `x` plaatsen **vooruit** geschoven in het alfabet (`a`–`z`), waarbij `x` het celnummer van die gevangene is (na `z` begin je gewoon weer bij `a`).

Om de echte namen terug te vinden, moeten de juniors elke letter dus `x` plaatsen **terugschuiven** in het alfabet (waarbij je vóór `a` terugspringt naar `z`; voor celnummers groter dan 26 tel je gewoon door rond het alfabet).

Stel dat de versleutelde lijst er als volgt uitziet:

```text
karcb 9
jqb 8
nqdf 12
ghwp 14
```

Wanneer we elke naam ontsleutelen door elke letter `x` plaatsen terug te schuiven:

- `karcb` (-9) wordt `brits` -> bevat `b`, `i`, `t` en `s` -> **verdacht!** (cel `9`)
- `jqb` (-8) wordt `bit` -> mist `s` -> niet verdacht.
- `nqdf` (-12) wordt `bert` -> mist `i` en `s` -> niet verdacht.
- `ghwp` (-14) wordt `stib` -> bevat `b`, `i`, `t` en `s` -> **verdacht!** (cel `14`)

De som van de celnummers van de échte verdachten is in dit voorbeeld opnieuw `9 + 14 = 23`.

Ontsleutel alle namen op je puzzelinput en pas opnieuw de regel uit Part One toe. **Wat is de som van de celnummers van alle échte verdachte gevangenen?**
