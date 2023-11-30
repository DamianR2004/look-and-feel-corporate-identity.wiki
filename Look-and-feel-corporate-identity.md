
# Analyseren

## Terugblik
Deze sprint heb ik vooral gewerkt aan het verbeteren van de favorieten-pagina. Deze userstory heb ik deze sprint afgemaakt. De vorige keer heb ik van Funda op 2 punten feedback gekregen. Dit waren : 

* Let op de responsiveness in de header

* Header nog onduidelijk

Deze 2 dingen in de header waren nog een probleem die ik moest oplossen voor dat deze user-story definitief af is. In deze wiki laat ik zien dat ik het heb aangepast en op welke manier. 

## Gebruik Github Projects

In het assessment kreeg ik de tip Projects binnen Github te gebruiken in plaats van trello. Dit zorgt voor een betere samenwerking binnen GitHub. Zo hoef ik niet iedere keer te wisselen naar trello om mijn voortgang bij te houden. Een ander voordeel is dat ik meteen issues kan aanmaken in de projects en ze meteen kan oplossen. Hieronder heb ik een link en image van het bord ingevoegd:

<img width="1512" alt="Scherm­afbeelding 2023-11-30 om 22 07 13" src="https://github.com/DamianR2004/look-and-feel-corporate-identity/assets/144007686/6f30a4eb-80f8-4dc8-a40c-f93d10a7664c">

[GitHub Projects LDCI](https://github.com/users/DamianR2004/projects/1/views/1)




# Ontwerpen

Voor deze keer heb ik niet heel erg veel moeten ontwerpen omdat alleen de header aangepast moest worden. Hiervoor heb ik een kleine schets in Figma gemaakt. Dit idee heb ik uiteindelijk nog verbeterd en doorgevoerd in de website. En het idee was een goede oplossing voor iets waar ik eerder tegenaan liep. Hieronder heb ik een image van de schets ingevoegd en de bijbehorende link: 


<img width="908" alt="Scherm­afbeelding 2023-11-30 om 22 24 33" src="https://github.com/DamianR2004/look-and-feel-corporate-identity/assets/144007686/63a2ecfa-7fac-4b6b-a8b3-e5808766cbfe">




[Figma schets Heading](https://www.figma.com/file/SNaMQgIfuOi8DnGf8PRjaY/Untitled?type=design&node-id=0%3A1&mode=dev)


# Bouwen 

Voor het bouwen heb ik deze keer gekozen om een darkmode theme aan de site toe te voegen. Tijdens de colleges hebben we geleerd hoe we een styleguide moeten maken voor de opdrachtgever. Sommige onderdelen die ik eerst niet gebruikte (basiskleuren) ben ik nu wel gaan gebruiken. 

Tijdens een ander college hebben we geleerd custom properties te gaan gebruiken. Dit heeft heel erg geholpen voor de consistentie en minder regels code in mijn website. Nu heb ik mijn kleuren en font-sizes een property gegeven en kan ik ze makkelijk implementeren in mijn website. Hieronder heb ik nog een image en een code snippet ingevoegd: 

<img width="298" alt="Scherm­afbeelding 2023-11-30 om 23 32 51" src="https://github.com/DamianR2004/look-and-feel-corporate-identity/assets/144007686/8edd1729-e1bc-4eab-b643-d7030d7dafcc">

[Custom Properties ](https://github.com/DamianR2004/look-and-feel-corporate-identity/blob/dc24d7858129e39d281e8c907e14ff7e2f903dbc/styles/style.css#L21-L39)


Ook hebben we geleerd hoe we onze CSS DRY kunnen schrijven. Dit betekend dat je zoveel mogelijk herhalingen binnen de code probeert weg te werken. Ik heb dit ook gedaan en heb ongeveer 20% van mijn CSS kunnen opschonen. Voor de volgende sprint ga ik nog eens kijken of ik het nog meer op kan schonen. In de 1.5.3 opdracht heb ik van mede-studenten gezien dat het mogelijk is.




# Integreren 

Hier is de live-link van mijn website

[Funda site Damian](https://damianr2004.github.io/the-client-website/)



# Testen

Ten slotte heb ik nog 3 testen gedaan. Dit was de lighthouse test voor toegankelijkheid + performance en ook nog een HTML validator. Voordat ik ze had gedaan kreeg ik bij de lighthouse test een score van 52. En bij de HTML validator 8 errors. Dit waren de problemen:

## Lighthouse test:
* Gebruik geen maximum-scale onder 5.0. Ik heb dit opgelost door deze code weg te halen en en mijn CSS aan te passen.
* Geef de buttons namen: Ik heb dit opgelost door titles te geven aan mijn buttons, nu kunnen mensen met een screenreader het ook horen.

Na dit toegepast te hebben heb ik nu een lighthouse score van 87, dus een hele grote verbetering. Hieronder heb ik nog een image toegevoegd:

<img width="1512" alt="Scherm­afbeelding 2023-11-29 om 11 21 57" src="https://github.com/DamianR2004/look-and-feel-corporate-identity/assets/144007686/574eab2b-2b1a-4181-bfd9-534cc8ddf481">






## Lighthouse performance test:

Ook heb ik nog een lighthouse performance test gedaan. Lars van Funda zei dat dit een goed idee was om progressie bij te kunnen houden van de snelheid van je website. Hier kreeg ik een score van 79 uit. Ik heb ook nog een image ingevoegd: 


<img width="1512" alt="Scherm­afbeelding 2023-11-29 om 14 00 47" src="https://github.com/DamianR2004/look-and-feel-corporate-identity/assets/144007686/d340ef22-31b7-4f77-992e-ca38efc6cd7f">




## HTML Validator:

* Verwijder niet afgesloten elementen(labels/divjes). Ik heb mijn HTML weer eens doorlopen en deze weggehaald of een afsluitende toegevoegd.
* Gebruik een label voor maar 1 input element

Nu heb ik in ieder geval al mijn errors opgelost en heb ik nog 1 warning open staat. Hier kijk ik tijdens de volgende sprint naar of ik dit nog kan verbeteren. Hieronder heb ik nog een image ingevoegd:


<img width="1512" alt="Scherm­afbeelding 2023-11-30 om 20 43 57" src="https://github.com/DamianR2004/look-and-feel-corporate-identity/assets/144007686/28d71ef8-8677-4b78-b4ea-523f05d08fbe">

## Issues

Ook heb ik nog enkele issues gekregen van 2e jaars, docenten en een collega op werk. Deze issues hebben mij erg geholpen om problemen in te zien en ze ook op te lossen. Ik heb er in totaal 4 gekregen dat waren deze 4:

* Vereenvoudig border-gebruik 

Eerst had ik een probleem met mijn border. Ik had graag gewild dat ik 1 borderlijn kreeg aan de onderkant van mijn lijst en avatars. Ik gebruikte eerst border, border-left en border-right. Ik kon dit veel makkelijker op lossen door border-bottom te gebruiken. Dit heb ik geïmplementeerd en nu werkt het nog beter, en ook met minder code.

* Geef semantische namen aan custom properties

Nog een ander puntje was dat de namen voor mijn custom properties niet helemaal in orde waren. Zo gebruikte ik kleurnamen als properties en ook de headers. Dit heb ik opgelost door deze namen aan te passen zodat ze universeler zijn om te gebruiken. 

* Schrijf je mediaquery's DRY

Ook gebruikte ik eerst dubbele code door 3 verschillende classes in mijn mediaquery precies dezelfde elementen te geven. Dit heb ik nu verholpen door dit beter te structureren en heb ik veel regels aan code kunnen weghalen. 

* Maak de header duidelijker 

Deze issue heb ik van een collega op werk gekregen. toen ik hem mijn website liet zien vond hij (net als de mensen bij Funda) dat een deel van mijn header nog niet helemaal duidelijk. Ik heb dit nu opgelost door extra tekst in mijn header te zetten en een tooltip toe te voegen. Nu is het weer duidelijk en weten mensen wat ze kunnen doen.

[Issues](https://github.com/DamianR2004/look-and-feel-corporate-identity/issues?q=is%3Aissue+is%3Aclosed)


## Feedback Funda:

Op woensdag 29 november 2023 hebben we weer een springreview/codereview van Funda gehad. Hier heb ik weer mijn website laten zien en heb ik ook weer feedback gekregen dat waren deze 4 dingen.

Tips:

* Zorg voor een switch dat je makkelijk van darkmode kan wisselen. 

Momenteel werkt de darkmode of lightmode alleen op basis van de preferences in de OS. Maar dat is niet handig voor mensen die dit niet weten. Dus moet ik nog een switch erin zetten. 

* Zorg dat je makkelijk terug kan naar de lijsten 

Momenteel ben ik nog niet bezig geweest met de user-story over de lijsten (dit is wel mijn plan voor de volgende keer) maar een tip was wel om alvast te kijken hoe je terug naar het hoofdmenu gaat. Voor nu is dat nog niet relevant maar ik zou er wel op moeten letten. 


Tops: 

* De site ziet er smooth uit

Lars was deze keer erg blij met het uiterlijk van de site. Ik had goed witruimte gelaten en alles zag er netjes uit, zowel op telefoon als laptop. Dus dat was erg fijn om te horen en ik weet dat ik de goede richting op ga. 

* Top dat je de testen laat zien

Ook was hij erg blij dat ik de 3 testen(lighthouse toegankelijkheid, lighthouse performance en W3C Validator) heb gedaan en aan hem iets zien. Hij gaf de tip om dit elke keer op te nemen in de wiki en te gaan vergelijken met de volgende sprint. Zo kan je zien dat je goed op weg bent. 


Deze tips ga ik voor mijn volgende sprint toepassen en de tops blijf ik natuurlijk mee doorgaan. Zo kom ik uiteindelijk uit op een goed product.


