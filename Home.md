Welcome to the all-human-wcag-audit wiki!

# intro

Ik heb voor de deeltaak WCAG audit een toegankelijkheidstest gedaan op een zelf uitgekozen website, namelijk www.obsvierwindstreken.nl. Ik heb eerst een geautomatiseerde test en vervolgens nog een handmatige test gedaan.

# lighthouse audit

Met lighthouse audit heb ik en test gerund op de toegankelijkheid van de site van basisschool De vierwindstreken. 

<img width="650" alt="image" src="https://github.com/wingsvn/all-human-wcag-audit/assets/144009709/c2373f3a-74fe-41a4-bd6c-f042c7b0bbc5">

Hieruit kwam de score 71 en dit waren de bevindingen:


_**names and labels**_

**“image elements do not have [alt] attributes”**

dit houdt in:
* Elementen, in dit geval ‘images’, hebben geen alternatieve beschrijving. In de code is er dus geen informatie te vinden over de ‘image’. Iemand met een visuele beperking die een screenreader uitvoert, krijgt dus geen beschrijving te horen over de ‘image’. 
oplossing
* een korte beschrijving toevoegen door in de html achter ‘image’ een [alt] toe te voegen.
* indien het element ‘image’ geen waarde heeft en als decoratie gebruikt wordt, kan er als nog een lege [alt] gebruikt worden.


**“links do not have a discernable name”**

dit houdt in:
* De links hebben geen herkenbare naam, er is geen alternatieve tekst die de links beschrijven.
* Iemand met een visuele beperking kan hierdoor moeilijker door de website navigeren wanneer hij een schermlezer wilt gebruiken.

oplossing
* Een alternatieve beschrijving toevoegen aan de link met een duidelijk beschrijving waarvoor de link dient.
* Zo kunnen mensen met een visuele beperking die een schermlezer gebruiken makkelijker navigeren door de website.
* eg. in dit geval gaat het om een menu bar, dus een alternatieve beschrijving zou kunnen zijn: <a href=http://websitexyz.com/>klik hier om de menubar open te klappen</a>



**_best practices_**

**“ [user-scalable=”no”] is used in ,meta name=”viewport” element or the [maximum-scale] attribute is less than 5”**

dit houdt in:

* [user-scalable=”no”]: De zoomfunctie op de browser is uitgeschakeld voor de eindgebruiker.
* [maximum-scale]: Geeft aan tot hoeverre de eindgebruiker de zoomfunctie op de browser kan gebruiken.
* Dit kan een probleem zijn voor iemand met een visuele beperking of iemand met low vision, omdat zij hun scherm niet kunnen vergoten.

oplossing

* [user-scalable=”yes”] of [user-scalable=”1.0”]
* [maximum-scale] mag niet lager zijn dan 2



_**aria**_

**“[aria-hidden=”true”] elements contain focusable descendents”**

dit houdt in:
* [aria-hidden=”true”] Elementen zijn zichtbaar in de browser, maar zijn niet zichtbaar voor eindgebruikers die schermlezer als hulpmiddel gebruiken.
* Deze elementen of informatie zijn niet toegankelijk  voor de eindgebruikers die een hulpmiddel zoals schermlezer gebruiken en zullen dus wat informatie missen.
* In dit geval gaat het om de zoekfunctie, er is een klikbare (interactieve) afbeelding met een zoekicon, maar hier moet eerst op geklikt worden voor je kan typen in de zoekbar.

<img width="299" alt="image" src="https://github.com/wingsvn/all-human-wcag-audit/assets/144009709/37f11108-5e26-4a93-83f5-34a3b848280c">
<img width="299" alt="image" src="https://github.com/wingsvn/all-human-wcag-audit/assets/144009709/3661cec0-8336-40ea-a40b-637e3aeb75d6">

oplossing
* Geen aria-hidden gebruiken voor de zoekfunctie.
* Voor de andere elementen kan aria-hidden wel gebruikt worden, deze interactieve elementen komen namelijk 2x voor op de website en dat is overbodig.



_**contrast**_

**“background and foreground colours do not have a sufficient contrast ratio’**

dit houdt in: 

* Het contrast tussen de achtergrond en de tekst op de voorgrond is niet voldoende.
* Dit maakt de tekst moeilijker leesbaar of zelfs niet-leesbaar voor mensen met low vision of kleurenblindheid.

oplossing
* Kleuren aanpassen door bijvoorbeeld een kleurencontrast aan te houden van 4.5:1 voor korte teksten en 3:1 voor grote stukken tekst.


**“links rely on color te be distinguishable”**

dit houdt in:

* Het contrast tussen linkjes en de omringende tekst is niet voldoende.
* Een eindgebruiker met een visuele beperking kan moeilijk een link onderscheiden van gewone tekst.
* Een eindgebruiker met een visuele beperking kan moeilijk visueel detecteren dat de tekst een link als functie heeft.

oplossing:
* Een minimale contrastverschil aanhouden van 3:1 tussen de link en de omringende tekst
* De link een andere stijling geven dan de omringende tekst, zodat de onderscheiding niet afhankelijk is van de kleur.





