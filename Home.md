Welcome to the all-human-wcag-audit wiki!

# intro

Ik heb voor de deeltaak WCAG audit een toegankelijkheidstest gedaan op een zelf uitgekozen website, namelijk www.obsvierwindstreken.nl. Ik heb eerst een geautomatiseerde test en vervolgens nog een handmatige test gedaan.

# lighthouse audit

Met lighthouse audit heb ik en test gerund op de toegankelijkheid van de site van basisschool De vierwindstreken. Hieruit kwam een score van 71.

<img width="454" alt="image" src="https://github.com/wingsvn/all-human-wcag-audit/assets/144009709/c2373f3a-74fe-41a4-bd6c-f042c7b0bbc5">
## bevindingen
Dit waren de bevindingen:
**_names and labels_**
**“image elements do not have [alt] attributes”**
dit houdt in:
* elementen, in dit geval ‘images’, hebben geen alternatieve beschrijving. In de code is er dus geen informatie te vinden over de ‘image’. Iemand met een visuele beperking die een screenreader uitvoert, krijgt dus geen beschrijving te horen over de ‘image’. 
oplossing
* een korte beschrijving toevoegen door in de html achter ‘image’ een [alt] toe te voegen.
* indien het element ‘image’ geen waarde heeft en als decoratie gebruikt wordt, kan er als nog een lege [alt] gebruikt worden.



