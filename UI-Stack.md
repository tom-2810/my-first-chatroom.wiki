# States

Een goede user interface experiënce hangt nauw samen met een UI-Stack-States. Deze bestaan uit:
* De "Empty/Blank State". De naam zegt het al, wanneer er geen content te tonen is, vangt deze state dit (informatief) af. Nodigt uit tot actie.
* De "Loading State". Met dit scherm zal de gebruiker geïnformeerd worden dat er iets word ingeladen. Bijvoorbeeld d.m.v. een Skeleton screen of laadbalk.
* De "Partial State". Er is iets van content te zien, maar nog niet zodanig compleet. Het impliceert het potentieel van het product.
* De "Error State". Maakt duidelijk aan de gebruiker, dat er iets mis is gegaan. Daarnaast geeft dit een gevoel van vertrouwen af, aangezien de fout wordt afgehandeld.
* De "Ideal State". Dit geeft het complete plaatje weer van het product. Dit is waar je de gebruiker naartoe wilt helpen.

![image](https://github.com/tom-2810/my-first-chatroom/assets/112861614/734eb43d-d5f6-4504-915e-c8bedc435d70)
https://www.scotthurff.com/posts/why-your-user-interface-is-awkward-youre-ignoring-the-ui-stack/

## Chatroom states

Deze states heb ik toegepast op mijn chatroom component.

### Empty State

Chat knop.

### Loading State

Berichten worden geladen en/of interface wordt ingeladen.

### Empty State

Nog geen berichten en/of geef username en avatar kleur.

### Partial State

Een bericht is verstuurd/ontvangen.

### Ideal State

Minimaal één bericht verstuurd én ontvangen.

### Error State

Verbinding verbroken. Automatisch verbinden, vervolgens handmatige verbind knop