Parate eenheden staan klaar om hulp te gaan verlenen. Soms is dit niet het geval, omdat de eenheid niet beschikbaar is (geen personeel of voertuig) óf omdat de eenheid al bezig is met hulpverlenen.

![gelijktijdigheid](https://github.com/brandweer-nl/fdsdoc/blob/main/images/gelijktijdigheid.png)

Gelijktijdigheid beschrijft de gevolgen voor de dekking indien meerdere incidenten op hetzelfde moment een beroep doen op hetzelfde beschikbare brandweermaterieel en -personeel. Gelijktijdigheid ontstaat als de meldkamer een beroep wil doen op een eenheid die reeds is ingezet. Inzicht in de kans op gelijktijdigheid is relevant voor de paraatheid. Het zegt namelijk iets over de mate waarin de brandweer erin kan voorzien dat de snelste eenheid ter plaatse komt.


**Algemene aandachtpunten**
* Het gaat hier niet om de gelijktijdigheid van incidenten (vraag) maar om het gelijktijdig willen aanspreken van een eenheid (aanbod). 
* Van belang is dat alle incidenten die een eenheid bezet houden hiervoor meetellen. Ondanks dat een eenheid bij een prio 2 incident staat is hij in de praktijk niet beschikbaar. 
* Het telt ook als een eenheid is gealarmeerd en weer wordt afgemeld. De eenheid is immers even bezet en komt niet als suggestie naar voren in GMS.
* Het systeem wordt gestuurd (bijvoorbeeld door een tactisch officier, of een herbezettingsregel) om een zo goed mogelijke dekking te leveren. Het kan dus wel zo zijn dan na een uur de lege plek van een eenheid wordt opgevuld en er dan geen gelijktijdigheid meer is. 
* De brandweer kent incidenten van een verschillende omvang, het kan dus zijn dat er meerdere eenheden reeds bezig zijn of juist meerder eenheden gevraagd worden. Zo kan er uiteindelijk een flink tragere opkomsttijd ontstaan.  



## Beschrijving impact gelijktijdigheid

![gelijktijdigheid](https://github.com/brandweer-nl/fdsdoc/blob/main/images/gelijktijdigheid2.png)

Beschrijf in het dekkingsplan dat er onzekerheid bestaat met behulp van de kans op gelijktijdigheid en de omvang ervan. Gelijktijdigheid kan impact hebben op de paraatheid van eenheden. Bij gelijktijdige incidenten is de aangewezen eenheid reeds ingezet bij een ander incident en niet beschikbaar. Schat daarom vooraf de kans op gelijktijdigheid in. De berekening van de kans op gelijktijdigheid kan complex zijn. De regio bepaalt zelf het ambitieniveau.

1. Maak een kwalitatieve [inschatting](#inschatting).
2. Kijk [empirisch](#empirisch) naar de realisatie en extrapoleer dit.
3. Maak een theoretische [kansberekening](#kansberekening).
4. Maak een [simulatie](#simulatie) om de gelijktijdigheid te prognosticeren.

***
### Inschatting




***
### Empirisch
Gelijktijdigheid kan op verschillende manieren inzichtelijk gemaakt worden. De meest toegankelijke wijze is door (in absolute aantallen) te meten hoe vaak het is voorgekomen in het verleden en, bij gelijkblijvende omgevingsfactoren, hier conclusies aan te verbinden voor de toekomst.

"Simpelweg" tellen hoe vaak het voorkomt. Te herleiden uit de GMS registratie van de meldkamer. Hoe vaak is een andere dan de aangewezen eenheid bij een incident omdat de aanwezen eenheid al bezig is?




*KVT benadering*

Verreweg de meeste veiligheidsregio’s maken (nog) gebruik van kazernevolgordetabellen (KVT) bij het inrichten en uitvoeren van brandweerzorg. Bij het inrichten wordt per voertuigtype en vak, in de regel aan de hand van “snelste eerst”, een volgorde bepaald van waarin voertuigen worden gealarmeerd. Bij het uitvoeren wordt aan de hand van benodigd voertuigtype en desbetreffende KVT het eerst beschikbare voertuig gealarmeerd. Een groot voordeel van deze werkwijze is dat het achteraf makkelijk te achterhalen is wanneer er sprake is geweest van gelijktijdigheid, zonder dat dit expliciet gemeten is.
Om gerealiseerde gelijktijdigheid inzichtelijk te maken zijn een aantal gegevens benodigd, te weten:

* kazernevolgordetabel (KVT)
* historisch overzicht van incidenten, *gekoppeld aan*
* historisch overzicht van ingezette eenheden, *met daarin*
* overzicht van voertuig statussen

Daarnaast is het van belang te bepalen over welke periode je de gelijktijdigheid wil meten. Van belang hierbij is een niet te kleine periode te kiezen, denk aan periodes van minimaal één jaar.


*IV-log file benadering*



**Aandachtspunten**
* Onderscheid maken tussen beschikbaarheid en gelijktijdigheid.
* Lastiger bij een dynamisch systeem. Bv herbezetting.
* Welke tijden gebruik je? Van het incident of de eenheid? Wan het originele incident of de tweede?

**Voorbeelden**

Invoegen link: Dashboard gelijktijdigheid Guido

Invoegen link: Voorbeeld Nick Flevoland




***
### Kansberekening
Een andere mogelijkheid betreft het uitdrukken van gelijktijdigheid in kansen in plaats van absolute aantallen, waardoor dit waarschijnlijk wat realistischer over zal komen. Hier worden modellen gebruikt van de werkelijkheid en niet de absolute aantallen. Dit vereist wat meer kennis van onder andere statistiek.



**Aandachtspunten**

**Voorbeelden**

Invoegen link: Arthurs gelijktijdigheids excel.

Voorbeeld visualisatie gelijktijdigheid op basis van kansberekening. Hier is te zien hoe vaak er een nieuw incident capaciteit vraagt terwijl er reeds capaciteit is ingezet. Het resultaat op de rechter as is dan het aantal keer ad hoc behoefte aan tankautospuiten. Dat geeft een beeld bij hoe vaak gelijktijdigheid voorkomt. 
![kansberekening gelijktijdigheid almere](https://github.com/brandweer-nl/fdsdoc/blob/main/images/gelijktijdigheid_almere.png)


***
### Simulatie
Gelijktijdigheid komt relatief weinig voor en kent veel toevalligheid. Wat je eigenlijk zou willen 1000 jaar naspelen en dán tellen hoe vaak het voorkomt. Wat is het gemiddeld maar ook hoe erg kan het worden als je pech hebt? Het naspelen noemen we simuleren. Denk aan "simcity". Zo kan je ook vooraf een kazerne verplaatsen en te kijken wat het effect ervan is. 


**Voorbeelden**

Invoegen link: Sim VRF/VRR/Nick

Invoegen link: Artikel Joep /  opzet VAA

