# intro

Ik heb voor de deeltaak WCAG audit een toegankelijkheidstest gedaan op een zelf uitgekozen website, namelijk www.obsvierwindstreken.nl. Ik heb eerst een geautomatiseerde test gedaan en vervolgens nog een handmatige test. 

# lighthouse audit

## toegankelijkheidsproblemen

Met lighthouse audit heb ik een test gerund op de toegankelijkheid van de website van basisschool De vierwindstreken. Hieruit kwam de score 71 en dit waren de bevindingen:

<img width="650" alt="image" src="https://github.com/wingsvn/all-human-wcag-audit/assets/144009709/c46ce7ac-2e81-4fcd-b91a-4952fafc7d7e">



_**names and labels**_

**“image elements do not have [alt] attributes”**

dit houdt in:
* Elementen, in dit geval ‘images’, hebben geen alternatieve beschrijving. In de code is er dus geen informatie te vinden over de ‘image’. Iemand met een visuele beperking die een screenreader uitvoert, krijgt dus geen beschrijving te horen over de ‘image’. 

oplossing:
* een korte beschrijving toevoegen door in de html achter ‘image’ een [alt] toe te voegen.
* indien het element ‘image’ geen waarde heeft en als decoratie gebruikt wordt, kan er als nog een lege [alt] gebruikt worden.


**“links do not have a discernable name”**

dit houdt in:
* De links hebben geen herkenbare naam, er is geen alternatieve tekst die de links beschrijven.
* Iemand met een visuele beperking kan hierdoor moeilijker door de website navigeren wanneer hij een schermlezer wilt gebruiken.

oplossing:
* Een alternatieve beschrijving toevoegen aan de link met een duidelijk beschrijving waarvoor de link dient.
* Zo kunnen mensen met een visuele beperking die een schermlezer gebruiken makkelijker navigeren door de website.
* eg. in dit geval gaat het om een menu bar, dus een alternatieve beschrijving zou kunnen zijn: a href=http:///website.com/>klik hier om de menubar open te klappen</a


**_best practices_**

**“ [user-scalable=”no”] is used in ,meta name=”viewport” element or the [maximum-scale] attribute is less than 5”**

dit houdt in:
* [user-scalable=”no”]: De zoomfunctie op de browser is uitgeschakeld voor de eindgebruiker.
* [maximum-scale]: Geeft aan tot hoeverre de eindgebruiker de zoomfunctie op de browser kan gebruiken.
* Dit kan een probleem zijn voor iemand met een visuele beperking of iemand met low vision, omdat zij hun scherm niet kunnen vergoten.

oplossing:
* [user-scalable=”yes”] of [user-scalable=”1.0”]
* [maximum-scale] mag niet lager zijn dan 2

_**aria**_

**“[aria-hidden=”true”] elements contain focusable descendents”**

dit houdt in:
* [aria-hidden=”true”] Elementen zijn zichtbaar in de browser, maar zijn niet zichtbaar voor eindgebruikers die schermlezer als hulpmiddel gebruiken.
* Deze elementen of informatie zijn niet toegankelijk  voor de eindgebruikers die een hulpmiddel zoals schermlezer gebruiken en zullen dus wat informatie missen.
* In dit geval gaat het om de zoekfunctie, er is een klikbare (interactieve) afbeelding met een zoekicon, maar hier moet eerst op geklikt worden voor je kan typen in de zoekbar.

oplossing:
* Geen aria-hidden gebruiken voor de zoekfunctie.
* Voor de andere elementen kan aria-hidden wel gebruikt worden, deze interactieve elementen komen namelijk 2x voor op de website en dat is overbodig.

<img width="275" alt="image" src="https://github.com/wingsvn/all-human-wcag-audit/assets/144009709/37f11108-5e26-4a93-83f5-34a3b848280c">
<img width="325" alt="image" src="https://github.com/wingsvn/all-human-wcag-audit/assets/144009709/3661cec0-8336-40ea-a40b-637e3aeb75d6">


_**contrast**_

**“background and foreground colours do not have a sufficient contrast ratio’**

dit houdt in: 
* Het contrast tussen de achtergrond en de tekst op de voorgrond is niet voldoende.
* Dit maakt de tekst moeilijker leesbaar of zelfs niet-leesbaar voor mensen met low vision of kleurenblindheid.

oplossing:
* Kleuren aanpassen door bijvoorbeeld een kleurencontrast aan te houden van 4.5:1 voor korte teksten en 3:1 voor grote stukken tekst.


**“links rely on color te be distinguishable”**

dit houdt in:
* Het contrast tussen linkjes en de omringende tekst is niet voldoende.
* Een eindgebruiker met een visuele beperking kan moeilijk een link onderscheiden van gewone tekst.
* Een eindgebruiker met een visuele beperking kan moeilijk visueel detecteren dat de tekst een link als functie heeft.

oplossing:
* Een minimale contrastverschil aanhouden van 3:1 tussen de link en de omringende tekst
* De link een andere stijling geven dan de omringende tekst, zodat de onderscheiding niet afhankelijk is van de kleur.

## goede uitkomsten

<img width="461" alt="image" src="https://github.com/wingsvn/all-human-wcag-audit/assets/144009709/3580b4fd-bc26-4dbb-919c-bb4cd0122ccb">


# handmatige toegankelijkheidstest

## keyboard test

Na de Lighthouse audit heb ik de handmatige keyboard test uitgevoerd. Hierbij controleer ik de website op toegankelijkheid door door de website heen te tabben. Het volgende viel mij op:

* Het gaat volgens de DOM order
* De interactieve elementen in de menu-bar hebben geen focus ring of iets dergelijks. Het is dus moeilijk te navigeren op de website door alleen te tabben, want je weet niet waar je bent op de pagina. Op de rest van de home-pagina krijg je ook geen enkele interactieve element zichtbaar via tabben.
* Op de overige pagina's binnen de vierwindstreken zijn de interactieve elementen wel beter zichtbaar, deze elementen zijn namelijk onderstreept, wanneer je er met de tab overheen gaat, maar er is nog steeds geen sprake van een focus ring of outline.

<img width="275" alt="image" src="https://github.com/wingsvn/all-human-wcag-audit/assets/144009709/b24dce81-fc0a-46ad-bd3d-bb1f6400b803">
<img width="275" alt="image" src="https://github.com/wingsvn/all-human-wcag-audit/assets/144009709/1cd4bd7f-ae3b-4284-9fbb-747eeb364213">



## screenreader test

Voor de screenreader test heb ik de Voice-over laten runnen op de website. Met een screenreader is de website een stuk toegankelijker dan met de keyboard. 
* De voice-over gaat op DOM order.
* Interactieve elementen op de homepagina hebben wel een focus ring.
* Hij gaat door de slideshow. Je krijgt dan : "jump to the next slide" te horen. Maar deze slides hebben verder geen toegevoegde waarde, want het zijn alleen foto's. De slides die eventueel wel een link hebben, hebben diezelfde link ook al in de menu-bar staan. Dus in principe is de voice-over op de slideshow overbodig.
* Veel non-interactieve elementen worden opgelezen. Voorbeelden zijn: de tekst onder het kopje 'contactgegevens', de afbeelding inNoord heeft geen [alt], hier in plaats wordt de http van de afbeelding opgelezen.

<img width="250" alt="Scherm­afbeelding 2023-10-17 om 23 09 34" src="https://github.com/wingsvn/all-human-wcag-audit/assets/144009709/fa22973a-c64d-4457-a6ad-03c97b206e90">


## interactive elements test

Voor de interactieve elementen test heb ik gekeken naar de zichtbaarheid van interactieve elementen.

* In de teksten zijn de interactieve elementen weergegeven in een andere kleur. Voor de meeste gebruikers zal dit geen probleem zijn. Maar iemand met een (tijdelijke) visuele beperking zal dit moeilijk of zelfs niet te onderscheiden zijn van de omringende tekst. 
* Interactieve- en niet-interactieve elementen hebben dezelfde stijling en zijn niet te onderscheiden van elkaar.
* Bij het hoveren over een interactieve element, kleuren ze nog eens in een andere kleur en krijg je een onderstreping, maar dit is niet zo toegankelijk voor motorisch beperkten.

<img width="213" alt="image" src="https://github.com/wingsvn/all-human-wcag-audit/assets/144009709/5793aa3e-1767-46f7-9698-f6598c0dd5ac">


## heading and landmark test

* Voor de navigatiebar is er wel gebruikt van de heading hiërarchie, maar verder op de pagina vrij weinig.




# wcag audit bespreking

Ik heb met een groepje van 5 studenten en een tweedejaarsstudent mijn WCAG audit bevindingen en oplossingen gepresenteerd. Ik heb uitgelegd over o.a. de naamgeving, user-scalable, interactieve elementen & contrast en afbeeldingen gebruikt zodat het makkelijker is te visualiseren.




