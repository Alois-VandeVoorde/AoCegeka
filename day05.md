# --- Day 5: De Boerderij van Scam Altman ---

## --- Part One ---

De gereconstrueerde camerabeelden van Dag 4 laten er geen twijfel over bestaan: **Scam Altman** is niet alleen met alle bits, maar ook met al het **RAM-geheugen** van de Cegeka AI-supercomputer gaan lopen!

Via een laatste spoor in de netwerklogs tracken de juniors hem helemaal tot aan een afgelegen **boerderij**. Ze kloppen aan bij de boer en vragen waar Scam Altman zich schuilhoudt. De boer krabt even op zijn achterhoofd: *"Voor wat hoort wat! Het hek van mijn paardenwei is vannacht kapotgegaan. Help mij eerst met mijn paard, dan wijs ik jullie waar die dief zit."*

De boer geeft de juniors een 2D-kaart van zijn wei (je puzzelinput), voorgesteld als een matrix van tekens:

- `X` stelt een **hek** voor.
- `0` stelt een **leeg stuk wei** voor.
- `P` stelt het **paard** voor.

Het paard kan zich alleen **horizontaal of verticaal** verplaatsen (boven, onder, links of rechts — niet diagonaal) en kan **niet over een `X` springen**. Het paard is **ontsnapt** zodra het een leeg veld (`0`) aan de **buitenrand** van de kaart bereikt (de bovenste rij, onderste rij, linker kolom of rechter kolom).

Om te weten hoeveel tijd ze nog hebben voordat het paard de vrijheid in galoppeert, willen de juniors berekenen hoe snel het paard kan ontsnappen als het de **kortste weg** neemt.

Bekijk bijvoorbeeld deze kleine wei:

```text
XX0XXXXX
X000X00X
X0P00000
X000X00X
XXXXX0XX
```

Het paard (`P`) staat op rij 2, kolom 2 (0-geïndexeerd). Er zijn drie gaten aan de buitenrand van de kaart: bovenaan `(0, 2)`, rechts `(2, 7)` en onderaan `(4, 5)`.

De kortste ontsnappingsroute gaat recht omhoog: `(2, 2) -> (1, 2) -> (0, 2)`. Het paard heeft dus maar **`2`** stappen nodig om te ontsnappen.

**Hoeveel stappen heeft het paard op jouw puzzelinput minimaal nodig om via de kortste weg te ontsnappen?**

---

## --- Part Two ---

Nu ze weten hoe snel het paard kan ontsnappen, moeten de juniors de wei opnieuw afsluiten. De boer heeft in zijn schuur nog precies **`4` extra hekken** liggen (in het kleine voorbeeld hieronder testen we eerst met **`2` extra hekken**).

Elk extra hek (`X`) mag op een willekeurig leeg veld (`0`) geplaatst worden — ook op een veld aan de buitenrand — maar natuurlijk niet op het paard (`P`) zelf. Je hoeft niet per se alle beschikbare hekken te gebruiken, al levert meer ruimte vaak ook meer hekken op.

De boer wil dat het paard **niet meer kan ontsnappen** (er mag dus geen enkel pad meer zijn van `P` naar een leeg veld `0` aan de buitenrand), én hij wil dat het paard een zo groot mogelijke wei overhoudt.

Bekijk opnieuw het voorbeeld van hierboven, maar nu met **`2` extra hekken**:

```text
XX0XXXXX
X000X00X
X0P00000
X000X00X
XXXXX0XX
```

Met slechts `2` hekken kunnen we niet alle drie de gaten aan de buitenrand dichtmaken. We moeten dus slim kiezen waar we de hekken plaatsen:

- Plaatsen we een hek op `(0, 2)` en een hek op `(2, 4)`, dan zit het paard veilig opgesloten in het linkergedeelte en heeft het `8` lege `0`-velden tot zijn beschikking.
- Plaatsen we het tweede hek één stap verder naar rechts, op `(2, 5)`, dan blijft het paard nog steeds opgesloten, maar krijgt het ook veld `(2, 4)` erbij:

```text
XXXXXXXX
X000X00X
X0P00X00
X000X00X
XXXXX0XX
```

Binnen deze omheining kan het paard **`9`** lege `0`-velden bereiken (het vakje van `P` zelf telt niet mee). Groter lukt niet met 2 hekken.

Op jouw echte puzzelinput heeft de boer precies **`4` extra hekken** beschikbaar.

**Wat is het maximaal aantal `0`-velden dat binnen de omheining (bereikbaar voor het paard) kan liggen zodat het paard niet meer kan ontsnappen?**
