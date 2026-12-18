# --- Day 2: De Beveiligde Serverruimte ---

## --- Part One ---

Na een korte blik op hun immense lijst uit de gevangenis van Leuven beseffen de juniors dat alle verdachte gevangenen persoonlijk gaan ondervragen veel te veel moeite kost. Ze nemen de eerste trein terug naar het kantoor van Cegeka en trekken opnieuw naar de **serverruimte** om daar verder naar aanwijzingen te speuren.

Er is alleen één probleem: de deur van de serverruimte zit op slot met een cijfercode. De juniors hadden het wachtwoord voor alle zekerheid op een gele Post-it naast de deur geplakt, maar een voorbijlopende **senior** heeft die meteen weggehaald (*"Security first, jongens!"*).

Gelukkig zijn de juniors niet voor één gat te vangen. Toen ze de code eerder zagen, was hen al een aantal opvallende patronen opgevallen, die ze als back-up op een kladblaadje hadden genoteerd:

- Het wachtwoord is een getal van **zes cijfers**.
- De waarde ligt binnen het bereik dat in je puzzelinput staat (grenzen inbegrepen).
- Minstens **twee aangrenzende cijfers** zijn gelijk (zoals `22` in `122345`).
- Van links naar rechts **dalen de cijfers nooit**; elk cijfer is gelijk aan of groter dan het vorige (zoals `111123` of `135679`).

Los van het bereik gelden dus de volgende voorbeelden:

- `111111` voldoet aan de regels (dubbele `11`, daalt nooit).
- `223450` voldoet **niet** aan de regels (dalend paar cijfers: `50`).
- `123789` voldoet **niet** aan de regels (geen twee gelijke aangrenzende cijfers).

**Hoeveel verschillende wachtwoorden binnen het bereik van je puzzelinput voldoen aan deze regels?**

---

## --- Part Two ---

Wanneer de juniors hun lijst met mogelijke wachtwoorden zien, blijkt het nog steeds wat veel om allemaal handmatig in te tikken op het klavier van de serverruimte. Net dan draait een van de juniors het kladblaadje om — op de achterkant staat nog een laatste notitie gekrabbeld:

- De twee aangrenzende gelijke cijfers maken **geen deel uit van een grotere groep** van dezelfde cijfers. (Met andere woorden: het wachtwoord moet minstens één groep van *exact* twee dezelfde aangrenzende cijfers bevatten.)

Met deze extra regel (nog steeds los van het bereik) geldt nu het volgende:

- `112233` voldoet aan de regels: de cijfers dalen nooit en alle herhaalde cijfers vormen groepen van exact twee.
- `123444` voldoet **niet langer**: de herhaalde `44` maakt deel uit van een grotere groep (`444`).
- `111122` voldoet **wel** aan de regels: ook al komt `1` vier keer na elkaar voor, er staat nog steeds een dubbele `22` in die exact twee cijfers lang is.

**Hoeveel verschillende wachtwoorden binnen het bereik van je puzzelinput voldoen nu aan alle regels?**
