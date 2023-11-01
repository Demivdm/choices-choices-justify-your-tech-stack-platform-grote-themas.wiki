# Justify your techstack

Mijn gekozen tech-stack bestaat uit:

* Docusaurus (framework)

* Wordpress (cms)

## User experience

### Wie zijn de gebruikers? (De doelgroep)

Het platofrm zal zich primair richten op docenten van de HvA (eventueel ook docenten van andere instellingen.) De groep docenten is erg breed en kan vaak verschillen van tech expertise. Sommige docenten zullen beter zijn met website en tools dan andere docenten met minder technische ervaring. 

### Waarvoor wordt het product gebruikt (Het doel)

De website wordt gebruikt door docenten om werkvormen te kunnen bekijken (en uploaden). Ideaal moet de website zelf "licht" zijn, omdat je van te voren niet weet hoe groot de geüploade video's zijn. Verder wordt de pagina voornamelijk bekeken op een groter scherm (laptop, desktop of tablet). Omdat er tijdens de colleges ook gebruik moet kunnen worden gemaakt van het platform moet het een snelle pagina worden, waar de docenten de bijgevoegde bestanden kunnen downloaden. 
Veel van de thema's op de pagina gaan over inclusiviteit, om hierbij aan te sluiten moet het een toegankelijke pagina worden. Om te kijken of Docusaurus toegankelijk is, heb ik op 3 verschillende websites een Lighthouse test gedaan. Over het algemeen lijken de websites die met Docusaurus gemaakt zijn een goede toegankelijkheid te hebben.

![image](https://github.com/Demivdm/choices-choices-justify-your-tech-stack-platform-grote-themas/assets/112861166/7fc57195-ea48-4130-a8cb-49a6bf68c0ee)
![image](https://github.com/Demivdm/choices-choices-justify-your-tech-stack-platform-grote-themas/assets/112861166/09591eae-a95f-441c-be4e-ac9e721d17ab)
![image](https://github.com/Demivdm/choices-choices-justify-your-tech-stack-platform-grote-themas/assets/112861166/0d2fb8ea-43de-4ebb-ab51-9920cc77e3df)

### UX conclusie

Omdat binnen de doelgroep de technische ervaring erg kan verschillen, is het de beste optie om het platform en de gebruikte tools zo simpel mogelijk te houden.


## Developer experience

Om te beginnnen met het kiezen van een site generator, heb ik op jamstack gekeken welke site generators er allemaal zijn. Om het mezelf iets makkelijker te maken heb ik gefiltert op alleen javascript site generators. Mijn eerste keuze ging uit naar Sapper.js omdat de template Svelte is, en dat is iets waar ik al een beetje ervaring mee heb. 

Na wat onderzoek kwam ik erachter dat Sveltekit de verbeterde versie is van Sapper, en dat het niet zoveel zin heeft om Sapper te gebruiken.

![image](https://github.com/Demivdm/choices-choices-justify-your-tech-stack-platform-grote-themas/assets/112861166/37913e55-7f29-4f71-a4f6-2d7eaa17c252)

Daarna ben ik voor Bowman gegaan. Een framework gebouwd op EJS en Node.js. Dit leek me makkelijker omdat het wederom een template heeft met een taal waar ik iets van ervaring mee heb. Omdat het een korte sprint is ben ik opzoek naar iets wat bij mijn project past, maar ook makkelijk te begrijpen is.(iets waarvoor ik geen nieuwe programmeertaal hoef te leren). 

Vervolgens ben ik begonnen met de [documentatie](https://waldronmatt.github.io/bowman/) van Bowman doorlezen. Hier begon het eerste probleem. Omdat Bowman heel klein is (19 sterren) was er op internet niet veel over te vinden. Daarnaast is de documentatie niet erg uitgebreid, en verspreid over de repository van het project. Op Youtube waren geen video's te vinden over hoe je met Bowman moet werken. Gezien de korte tijd die ik heb om een tech-stack te kiezen en de pagina daarin te zetten, leek het me niet handig om iets te kiezen met zo weinig documentatie, en opzoek mogelijkheden. 

Uiteindelijk ben ik voor Docusaurus gegaan omdat deze sitegenerator op React is gebouwd, wat voor mijn persoonlijke ontwikkeling fijn is. React wordt in het werkveld veel gebruikt, en ik heb er nog weinig ervaring mee. Wel is er veel op het internet over zowel React als Docusaurus te vinden. Docusaurus heeft een prettige pagina met een goede documentatie, dit zorgt ervoor dat ik een goede start kan maken.

Qua CMS ben ik voor Wordpress gegaan omdat het over het algemeen veel gebruikt wordt, maar ik heb er zelf nog nooit mee gewerkt. Op het eerste gezicht lijkt wordpress me een goede cms omdat er veel over te vinden is. Daarnaast vind ik dat het dashboard er overzichtelijk uitziet. De enige uitdaging die ik voor nu zien gaat over het uploaden van video's. Op het moment weet ik nog niet hoe gemakkelijk dat gaat zijn. 

### Team expertise

Hoewel React waarschijnlijk nieuw is voor (sommige) van mijn teamgenoten denk ik dat het met alle informatie die online en op de website is te vinden, prima te doen is. 

Ook zijn er meer dan [7000 GitHub repositories](https://github.com/facebook/docusaurus/forks) waarbij Docusaurus wordt gebruikt, wat aantoont dat er genoeg developers bezig zijn met Docusaurus. Dit betekent ook dat er veel voorbeelden beschikbaar zijn.

Wordpress kan ik voor nu als CMS voor mijn teamgenoten nog niet goed onderbouwen, anders dan dat het veelgebruikt en simpel lijkt. Ik kom later terug op mijn ervaring met Wordpress als CMS.

## Content management experience

Voor nu heb ik voor Wordpress gekozen omdat het me makkelijk lijkt om content toe te voegen. Daarnaast ziet het dashboard er overzichtelijk uit. Voor de complete content management experience moet ik nog een website opzetten en hier zelf content aan toevoegen.

## Wordpress + Docusaurus review

Ik vond Docusaurus in combinatie met Wordpress geen succes. Het installeren van Wordpress duurde lang en was niet makkelijk. Ik heb geprobeerd mySQL en phpmyadmin te installeren, maar dit ging niet zonder errors. Uiteindelijk heb ik dit probleem opgelost door XAMP te installeren. Daarna ging de installatie van wordpress vrij makkelijk. Vervolgens kwam ik erachter dat je geen standaard geen custom queries kan maken. Hiervoor heb ik een aantal plugins gedownload. Op dit punt was ik al niet meer zo enthousiast over Wordpress, omdat er veel plugins geinstalleerd moesten worden om alleen de data op te kunnen halen. De hoeveelheid plugins die ik moest downloaden dragen niet bij aan een developers experience. 

![wordpress-error](https://github.com/Demivdm/choices-choices-justify-your-tech-stack-platform-grote-themas/assets/112861166/4a728405-1408-4fac-87d4-2c0fbc1f51c2)

![docusaurus-page-refrence-err](https://github.com/Demivdm/choices-choices-justify-your-tech-stack-platform-grote-themas/assets/112861166/53a7bca1-7211-4071-b110-0d63df4da929)

Uiteindelijk heb ik aan de hand van een React tutorial geprobeerd de data op te halen. Maar nu blijkt dat de code van de react tutorial niet werkte voor Docusaurus omdat het meer is gebaseerd op markdown. Een pagina op basis van markdown bleek uiteindelijk toch geen juiste keuze voor de pagina die ik ging maken. Wordpress bleek niet erg compatibel met Docusaurus. Daarom heb ik geprobeerd terug te gaan naar een framework wat ik wel kende, om te kijken of dit beter werkte in combinatie met Wordpress.

Vervolgens heb ik geprobeerd Wordpress te koppelen aan Svelte. Natuurlijk moest ik eerst een plugin installeren. Ik heb een plugin van Graphql geinstalleerd, omdat ik ook een beter idee had hoe ik moet graphql data op moet halen. Vervolgens heb ik een env bestand aangemaakt met hierin een link naar de database. Het ophalen van de data ging bijna goed, ik liep alleen weer vast op het ophalen van data. Met console.log heb ik geprobeerd de data te loggen om te kijken waar het fout ging. Maar de data lijkt niet helemaal goed aan te komen, wanneer ik de query log krijg ik hem leeg terug. Daarnaast lijkt er iets mis te zijn met mijn array. Uiteindelijk ben ik met Svelte, graphql en Wordpress wel verder gekomen dan met alleen docusaurus en wordpress.



## Bronnen

* https://docusaurus.io/showcase

* https://jamstack.org/generators/bowman/

* https://docusaurus.io/docs/category/getting-started