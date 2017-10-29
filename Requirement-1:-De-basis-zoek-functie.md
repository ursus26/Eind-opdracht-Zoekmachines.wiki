## Hoe geïmplementeerd?
Voor de basis zoekfunctie is als front end een zelf geschreven HTML pagina gebruikt en als backend Elastic Search. De app.py haalt de query uit de HTML en geeft deze door aan Elastic Search. De .csv bestanden zijn omgezet naar .json bestanden, zodat Elastic Search deze kan gebruiken. Elastic Search gebruikt dan zijn Relevance Scoring om relevante resultaten voor de query te geven.

Er kan bij het zoeken gekozen worden om op de titel of om op de beschrijving te zoeken. Er is gekozen om er dus een soort van forum style zoekmachine van te maken. Je zoekt dus niet door de antwoorden van de vragen heen maar door de titel of beschrijving.

Elastic Search zijn relevante scoring bestaat uit verschillende stappen. De eerste stap is kijken naar welke documenten een eventuele boolean expression matchen. Vervolgens wordt de TF/IDF berekend. Daarna wordt er genormaliseerd op de 'field length'. Vervolgens wordt dit allemaal samengevoegd en in een vector space model geplaatst. Meer over hoe Elastic Search precies zijn relevantie bepaald kan [hier](https://www.elastic.co/guide/en/elasticsearch/guide/current/scoring-theory.html) gevonden worden.

De resultaten van Elastic Search worden daarna via python weer doorgegeven aan de HTML in de vorm van een resultaten pagina (SERP). Deze resultaten zijn dus gesorteerd aan de hand van de 

## Wat werkt en wat werkt niet?
Alles wat er van een basis zoekfunctie verwacht wordt werkt. 

## Evaluatie van kwaliteit
Working on it.