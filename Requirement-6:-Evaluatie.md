## Information needs
Voor het evalueren van onze zoekmachine zijn de volgende information needs & queries opgesteld:

### Topic 1
**Query:** prijs uitlaten honden

**Beschrijving:** Ik wil weten hoeveel mensen ongeveer vragen voor het uitlaten van honden. De prijs moet in de vraag staan, samen met de leeftijd en het gaat over het uitlaten van honden.
### Topic 2
**Query:** Hoge gebouwen Nederland

**Beschrijving:** Ik wil weten welke hoge gebouwen er in Nederland staan. In de vraag moet een gebouw staan met de vraag naar de hoogte, of een vraag naar de hoogte van een gebouw.
### Topic 3
**Query:** beste games

**Beschrijving:** Ik ben benieuwd naar welke games goed worden ontvangen door de community. De post moet een videogame omschrijven of vragen naar een wat populair is onder videogames.
### Topic 4
**Query:** tentamen leren

**Beschrijving:** Ik wil graag weten hoe ik het mij het beste kan voorbereiden op een tentamen. De vraag heeft te maken met hoe je goed kunt leren voor een tentamen.
### Topic 5
**Query:**  Xbox AND (playstation OR PS) 

**Beschrijving:** Ik wil weten wat beter is, een xbox of een playstation. Ik de vraag of description moet het gaan over de verschillen van playstation en Xbox. 


## Kappa
![Kappa](https://i.imgur.com/cPTpHyz.png)  
P(a) = (17 + 26) / 50 =  0,86  
P(non relevant) = (39 + 40)/(50 + 50) = 0,79  
P(relevant) = (11 + 10) / (50 + 50) = 0,21  
P(e) = 0,79^2 + 0,21^2 = 0,67  
K = (0,86 - 0,67) / (1 - 0,67) = 0,57  
De zoekmachine heeft een kappa score van 0,57.   

## Average Precision
![Precision](https://i.imgur.com/e7KD0SE.jpg)  
De average precision die uit de bovenstaande grafiek volgt is 0,7.

## Conclusies
De Kappa score is aan de lage kant terwijl de average precision goed is. De kappa is laag omdat het vrij moeilijk is om van de resultaten te beoordelen of deze wel of niet nuttig zijn. Aangezien de vragen en de antwoorden erg uiteen lopen is het moeilijk om het eens te zijn over dat hetzelfde resultaat nuttig is. De ene judge is strenger dan de andere is. MRS stelt dat: _"though the precise cutoffs depend on the purposes for which the data will be used"_. Aangezien goeievraag een database heeft waar gebruikers zelf de vragen en antwoorden kunnen submitten is het lastig om antwoorden te krijgen op queries, lastiger als bijvoorbeeld wikipedia. Er is namelijk over lang niet elk onderwerp een vraag gesteld. Deze goeievraag zoekmachine is dan ook niet gebouwd om feitelijke kennis uit te halen, waardoor wij vrij tevreden zijn met de kappa en de average precision.

## Veranderen van ranking
We hebben de ranking veranderd naar een ranking van meest recent gestelde vragen naar oudere vragen. De kappa score en precision kelderen hierdoor naar beneden. We kwamen uit op een kappa van 0,2 en een average precision van ongeveer 0,4. Hieruit blijkt dat het belangrijk is om een goede ranking in de zoekmachine te hebben. Op datum sorteren zorgt vaak niet voor het tonen van de resultaten die een gebruiker wilt zien.