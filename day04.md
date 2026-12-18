# --- Day 4: De Bewakingscamera's ---

## --- Part One ---

Nu de XMAS-versleuteling van de debugconsole is gekraakt, kunnen de juniors eindelijk de systeemlogs van de AI-supercomputer lezen. En daar wacht een verrassing: vlak voordat de supercomputer uitviel, heeft iemand de serverruimte betreden en handmatig de geheugenbanken gewist!

Om te ontdekken wie er achter de sabotage zit, duiken de juniors meteen in de back-up van de **bewakingscamera's** in de serverruimte. Helaas is ook het camerasysteem zwaar beschadigd. De video's zijn niet meer in één stuk opgeslagen; in plaats daarvan vinden de juniors enkel nog:

1. Een lijst met **beschikbare video-fragmenten** uit de compressiebuffer van de camera (de eerste regel van je puzzelinput, gescheiden door komma's).
2. Een lijst met **gezochte opnamesequenties** die ze willen reconstrueren (één sequentie per regel, na de lege regel).

Elke letter in een fragment of sequentie stelt een type videoframe voor: `d` (donker), `l` (licht), `m` (beweging), `s` (statisch) en `f` (flits). Omdat de camera herhaalde frame-patronen opslaat in een herbruikbare buffer, mag elk beschikbaar video-fragment **onbeperkt vaak** gebruikt worden — maar de volgorde van de letters binnen een fragment mag niet omgedraaid worden.

Bijvoorbeeld:

```text
d, lm, m, f, df, mf, lmd, fm

dlmf
mflmd
dlmsd
dfmlm
lmmf
flmd
sfdlm
dflmmf
```

Met de beschikbare fragmenten `d`, `lm`, `m`, `f`, `df`, `mf`, `lmd` en `fm` kijken de juniors welke opnamesequenties überhaupt te reconstrueren zijn door fragmenten naadloos achter elkaar te plakken:

- `dlmf` is **mogelijk**, bijvoorbeeld met `d`, `lm`, `f`.
- `mflmd` is **mogelijk**, bijvoorbeeld met `mf`, `lmd`.
- `dlmsd` is **onmogelijk**: er bestaat geen combinatie van fragmenten die deze sequentie vormt.
- `dfmlm` is **mogelijk**, bijvoorbeeld met `df`, `m`, `lm`.
- `lmmf` is **mogelijk**, bijvoorbeeld met `lm`, `mf`.
- `flmd` is **mogelijk**, bijvoorbeeld met `f`, `lmd`.
- `sfdlm` is **onmogelijk**.
- `dflmmf` is **mogelijk**, bijvoorbeeld met `df`, `lm`, `mf`.

In dit voorbeeld zijn **`6`** van de 8 opnamesequenties te reconstrueren.

**Hoeveel van de opnamesequenties in je puzzelinput kunnen worden gereconstrueerd met de beschikbare video-fragmenten?**

---

## --- Part Two ---

Wanneer de juniors de eerste gereconstrueerde beelden afspelen, merken ze een probleem: dezelfde sequentie van frames kan op meerdere manieren uit verschillende fragmenten worden opgebouwd, en elke combinatie levert net iets andere tijdstempels en metadata op.

Om in te schatten hoeveel mogelijke versies van de camerabeelden ze moeten nakijken om de echte dader te ontmaskeren, willen de juniors voor elke opnamesequentie precies weten op **hoeveel verschillende manieren** die kan worden opgebouwd uit de beschikbare fragmenten.

Kijk opnieuw naar het voorbeeld van hierboven:

- `dlmf` kan op **`1`** manier gemaakt worden:
  - `d`, `lm`, `f`
- `mflmd` kan op **`4`** manieren gemaakt worden:
  - `m`, `f`, `lm`, `d`
  - `m`, `f`, `lmd`
  - `mf`, `lm`, `d`
  - `mf`, `lmd`
- `dlmsd` is onmogelijk (**`0`** manieren).
- `dfmlm` kan op **`3`** manieren gemaakt worden:
  - `d`, `f`, `m`, `lm`
  - `d`, `fm`, `lm`
  - `df`, `m`, `lm`
- `lmmf` kan op **`2`** manieren gemaakt worden:
  - `lm`, `m`, `f`
  - `lm`, `mf`
- `flmd` kan op **`2`** manieren gemaakt worden:
  - `f`, `lm`, `d`
  - `f`, `lmd`
- `sfdlm` is onmogelijk (**`0`** manieren).
- `dflmmf` kan op **`4`** manieren gemaakt worden:
  - `d`, `f`, `lm`, `m`, `f`
  - `d`, `f`, `lm`, `mf`
  - `df`, `lm`, `m`, `f`
  - `df`, `lm`, `mf`

Tellen we alle mogelijkheden over alle opnamesequenties bij elkaar op, dan krijgen we `1 + 4 + 0 + 3 + 2 + 2 + 0 + 4 = 16` verschillende reconstructies in totaal.

*(Tip: op de echte puzzelinput loopt dit aantal enorm snel op — een aanpak met dynamisch programmeren of memoization is noodzakelijk!)*

**Wat is de som van het aantal verschillende manieren waarop alle opnamesequenties in je puzzelinput kunnen worden gereconstrueerd?**
