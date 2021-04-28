# Exclusive Design Principles

### Study situation

Om uiteindelijk een gespecialiseerde ontwerper te worden, voor een grote, diverse gebruikersdoelgroep met diverse handicaps, moeten er verschillende situaties bestuderen. Ook weten we vaak niet de context, van mensen die te maken hebben met wat voor beperking dan ook. 

Deze situaties kunnen per persoon (en beperking) verschillen. Door het bestuderen van deze personen en beperkingen, wordt je genoodzaakt om jezelf bewust te maken van de verschillende contexten, en hiervoor te ontwerpen.

### Ignore conventions

De conventies die ontworpen worden, zouden eigenlijk gemaakt moeten worden voor degene waarvoor ontworpen wordt. Echter is het veelal het geval dat de conventies, zijn ontworpen door, en dus ook voor ontwerpers. De ontwerpers houden nauwelijks tot geen rekening met de mensen die niet weten hoe een web applicatie of pagina gebruikt moet worden. Hierdoor is het handig om uitvoerig te testen of de conventies werken voor degene waarvoor ontworpen wordt, namelijk de gebruikers. 

### Prioritize identity

Het schetsen van een situatie voor een gebruiker met een beperking, is een stap in de goede richting, echter is het actief betrekken van deze personen in het ontwikkelings proces van een grotere waarde. Door uitvoerig te testen, leidt dit tot nieuwe inzichten en kennis over deze doelgroep. Wanneer al deze aspecten gecombineerd wordt met de kennis van de ontwerper/ontwikkelaar, leidt dit tot een eindproduct wat goed bij de doelgroep aan sluit.

### Add nonsense

Ontwerpen / ontwikkelen voor een gebruiker met een handicap was voor mij tot op heden een onbekend terein. Door het toevoegen van abstract element, kan het een hulpmiddel zijn om onbekende elementen te ontdekken. Deze elementen kunnen het ontwerp laten opbloeien, wat het vervolgens leuk maakt om te gebruiken.


---
---
# Toegepaste Exclusive Design Principles

### Study situation

Door gericht te kijken naar de tools waar Roger over beschikt, kan ik mijn ontwerp hierop aanpassen. Zo is **SuperNova** de screen-reader welke hij gebruikt, hier zitten diverse beperkingen aan. 

Het is daarom van belang om goed te kijken naar diverse punten, welke beter kunnen tijdens het gebruik van SuperNova of een andere screen-reader, om zo het ontwerp voor Roger aan te passen. 

### Ignore conventions

In mijn eerste test heb ik Roger een tabel voorgelegd, welke semantisch in orde was. Hierbij kwam ik al snel tot de conclusie dat dit voor Roger niet goed leesbaar is aan de hand van zijn screen-reader. Ook na zelf testen, met onder meer [aria labels](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Techniques/Using_the_aria-label_attribute), heeft niet geleid tot een bruikbare tabel voor Roger. 

Aan de hand hiervan, heb ik ervoor gekozen om een op maat gemaakte screenreader te schrijven in JavaScript, welke perfect aansluit bij de wensen van Roger. 


### Prioritize identity

Roger heeft aangegeven tijdens de test-momenten dat hij steeds afhankelijker wordt van geluid. Doordat zijn zichtveld verslechterd, is het van belang dat hij met onder meer een screen-reader op zijn laptop, of de Voice-Over functie op zijn iPhone, goed begeleidt wordt. 

De interface van de applicatie heb ik dusdanig hier op aangepast, zodat de bediening hiervan precies binnen de grenzen van Roger ligt.


### Add nonsense

Om wat __Nonsense__ toe te voegen aan het ontwerp heb ik diverse keyboard short-cuts toegevoegd welke de tabel van kleur veranderd. Op basis hiervan kan Roger dan zelf bepalen in wat voor kleur hij de website wilt gebruiken. 

## Source:

[Vasilis van Gemert — Exclusive Design](https://exclusive-design.vasilis.nl/principles/)
