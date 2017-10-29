## Hoe geïmplementeerd?
Voor de basis zoekfunctie is als _frontend_ een zelf geschreven HTML pagina gebruikt en als _backend_ Elastic Search. De app.py haalt de query uit de HTML en geeft deze door aan Elastic Search. De .csv bestanden zijn omgezet naar .json bestanden, zodat Elastic Search deze kan gebruiken. Elastic Search gebruikt dan zijn Relevance Scoring om relevante resultaten voor de query te geven.

Er kan bij het zoeken gekozen worden om op de titel of om op de beschrijving te zoeken. Er is gekozen om er dus een soort van forum style zoekmachine van te maken. Je zoekt dus niet door de antwoorden van de vragen heen maar door de titel of beschrijving.

Elastic Search zijn relevante scoring bestaat uit verschillende stappen. De eerste stap is kijken naar welke documenten een eventuele boolean expression matchen. Vervolgens wordt de TF/IDF berekend. Daarna wordt er genormaliseerd op de 'field length'. Vervolgens wordt dit allemaal samengevoegd en in een vector space model geplaatst. Meer over hoe Elastic Search precies zijn relevantie bepaald kan [hier](https://www.elastic.co/guide/en/elasticsearch/guide/current/scoring-theory.html) gevonden worden.

De resultaten van Elastic Search worden daarna via python weer doorgegeven aan de HTML in de vorm van een resultaten pagina (SERP). Deze resultaten zijn dus gesorteerd aan de hand van de relevantie score van Elastic Search. Op de resultaten pagina is de titel van de vraag en de beschrijving te zien. Wanneer er op 'Ga naar vraag' wordt geklikt, worden de antwoorden ook zichtbaar (samen met een wordcloud, zie [requirement 3](https://github.com/ursus26/Eind-opdracht-Zoekmachines/wiki/Requirement-3:-Wordcloud), en een timeline, zie [requirement 4](https://github.com/ursus26/Eind-opdracht-Zoekmachines/wiki/Requirement-4:-Timeline) ). Deze antwoorden staan op datum gesorteerd, de meest recent geposte antwoorden staan bovenaan, net als op een forum en op de site van goeievraag.nl.

## Wat werkt en wat werkt niet?
Alles wat er van een basis zoekfunctie verwacht wordt werkt. Er kan gezocht worden met boolean operators, er is een overzichtelijke SERP (met de datum, titel en beschrijving) en er kan worden doorgeklikt naar de volledige pagina over een bepaal resultaat.

## Evaluatie van kwaliteit
Elastic Search zorgt voor erg goede resultaten. Daarnaast is de SERP overzichtelijk gebleven door niet gelijk de antwoorden te laten zien (aangezien sommige vragen meer dan 15 antwoorden hebben, en dit dan een erg lange pagina zou worden). Wij zijn erg tevreden met het resultaat.