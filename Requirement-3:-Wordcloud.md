## Hoe geïmplementeerd?
Er is gekozen om de wordcloud per vraag te laten zien. De wordcloud wordt zichtbaar op de pagina waar de antwoorden van de vragen zichtbaar zijn. Er is hiervoor gekozen omdat een wordcloud van elke vraag op de resultaten pagina (dus zonder door de klikken naar de antwoorden) erg onoverzichtelijk werd. Dit neemt de functionaliteit van de wordcloud, het snel zien van welke woorden veel voorkomen in de resultaten, niet weg, aangezien deze bovenaan de pagina met de antwoorden wordt weergeven. Hierdoor kan dus nog steeds snel bepaald worden of de antwoorden nuttig zijn om te bekijken of dat het niet de informatie is waar naar gezocht wordt. Wij vonden de overzichtelijkheid belangrijker dan een extra klik.

In de app.py worden de stopwords en de leestekens uit de antwoorden gehaald. Vervolgens worden deze toegevoegd aan een dictionary en wordt de term frequency bepaald aan de hand van een counter. Deze informatie wordt doorgegeven aan de HTML, die de wordcloud presentatie daarna maakt.

## Wat werkt en wat werkt niet?
Er is gekozen om geen gebruik te maken van de IDF of feature selection, aangezien wij juist vonden dat dit de wordcloud slechter maakt. Aangezien de vragen vrij uiteenlopen qua onderwerpen, en de document frequency van woorden juist heel erg uiteen ligt in deze collectie, liet de wordcloud na het gebruiken van de IDF of feature selection juist niet goed meer zien waar de antwoorden over gingen. Hierdoor is er voor gekozen om de TF te gebruiken. Deze geeft een goede representatie van waar de antwoorden van een vraag over gaan.

Daarnaast zijn de posities van de wordcloud vastgesteld in de HTML. Het woord met de hoogste TF staat nu bijvoorbeeld altijd op de 4e plek. Echter hoeven er op deze manier geen extra modules te worden geïmporteerd, en hoeft de wordcloud niet opgeslagen te worden in een .png om vervolgens weer ingeladen te worden in de HTML, wat de pagina relatief snel maakt.

## Evaluatie van kwaliteit
Wij zijn vrij tevreden met het resultaat. De wordcloud laat over het algemeen goed zien waar de antwoorden over gaan doordat er alleen is gekozen door de TF te gebruiken. Het enige waar we niet helemaal tevreden over zijn is dat de posities van woorden in de wordcloud hetzelfde zijn bij elke vraag, maar qua performance was dit te beste optie.

