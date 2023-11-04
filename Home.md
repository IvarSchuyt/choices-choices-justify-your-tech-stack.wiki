# Tech stack Nuxt/Sanity

## Keuze voor mijn tech stack
Tijdens de introductie van deze opdracht kregen we te horen dat we op jamstack moesten zoeken naar een tech stack die we uit wilden proberen. Voor mijn doelgroep waren de belangrijkste punten accessibility en performance. Er zijn een hele hoop verschillende leden van de OBA, waaronder ouderen en (visueel) gehandicapte mensen. Ik moest dus de juiste combinatie van CMS en framework kiezen om er voor te zorgen dat de performance en accessibility zo goed mogelijk zijn.

Na wat rondgekeken te hebben besloot ik om als eerste een CMS te kiezen en vervolgens een framework wat daar bij aansluit. Ik koos voor het CMS 'sanity.io', omdat ik geen zin had in een ingewikkeld CMS en wat klinkt er simpeler dan Sanity. Toen ik wat dieper inging op Sanity, zag ik dat het er super overzichtelijk en simpel uitzag en dat leek me erg fijn om mee te werken. Op de site van sanity stond dat het met heel veel frameworks werkte.

Precies toen ik na aan het denken was over mijn framework, vroeg ik wat raad aan Cyd en ze zei dat Nuxtjs redelijk wat lijkt op Sveltekit en toen was ik verkocht. Volgens chatgpt had het framework een kleine learningcurve, goede performance en goede SEO-optimalisatie. Mijn keuze stond vast toen ik op internet officiële documentatie vond van Nuxt en Sanity, het zag er veelbelovend uit.

## User experience
De doelgroep van mijn site is iedereen die een abonnement heeft bij de OBA. Ze willen een duidelijk overzicht van wat ze allemaal doen en nog extra kunnen met hun abonnement. Ook willen ze natuurlijk een snelle en toegankelijke site.

![image](https://github.com/IvarSchuyt/choices-choices-justify-your-tech-stack/assets/112855849/46da3fc2-d8d9-4e68-8d1f-465f3b744289)
![image](https://github.com/IvarSchuyt/choices-choices-justify-your-tech-stack/assets/112855849/bae523a6-4ee5-4053-9722-fa538714636b)
![image](https://github.com/IvarSchuyt/choices-choices-justify-your-tech-stack/assets/112855849/daf46630-3b7c-431c-82f9-664504bd9aba)

Na het doen van een lighthouse test voor desktop en mobiel schrok ik een beetje. De performance van mijn pagina is erg slecht. Ook kan de accessibility wat beter. Dat de accessibility niet voldoende is, had ik al verwacht. Ik kreeg het namelijk niet voor elkaar om een 'head' toe te voegen aan mijn pagina. Daardoor kon ik dus geen titel en taal aan de pagina. De performance is dus ook niet goed en dat komt volgens de lighthouse door node_modules. Ik weet nog niet hoe ik dit op kan lossen, maar ik denk dat ik de modules moet laten negeren.

Nadat ik dit probleem aan Marco vertelde, zei hij dat ik gewoon handmatig een head in mijn pagina kon zetten. Dit loste al mijn problemen in 1 klap op.

![image](https://github.com/IvarSchuyt/choices-choices-justify-your-tech-stack/assets/112855849/292d2eb8-2011-4685-8cc6-25682e655122)


## Developer experience
Tijdens het opzetten van de tech stack zocht ik op verschillende plekken naar de juiste documentatie. Ik zag al snel dat er een speciale documentatie was voor de combinatie van mijn framework en CMS. De documentatie is erg goed te volgen en is naar mijn mening [bijna compleet](https://github.com/IvarSchuyt/choices-choices-the-tech-stack/wiki/Wiki#proces-setup). Bij het opstarten miste ik nog 1 regel in de terminal die er voor zorgde dat ik kon starten. 

Ik vind de routing van mijn framework erg fijn. Het lijkt heel erg op die van sveltekit, waar er ook een nieuwe route voor je wordt gemaakt wanneer je een nieuwe pagina maakt. Nuxtjs heeft ook een devtool met super veel opties die erg handig voor je kunnen zijn als developer.

## Content management experience
Het CMS is me erg bevallen. Het is een super simpele en overzichtelijk systeem. De learning-curve is erg klein en ik denk dat de gemiddelde opdrachtgever dut een fijne CMS vindt. Ook als developer wen je er redelijk snel aan en hoef je maar in een paar in een paar bestanden dingen aan te passen. Na met het CMS gewerkt te hebben, denk ik dat je als opdrachtgever 0 codekennis nodig hebt om de contentvelden in te vullen.

## Presentatie
![e967b3de-9858-44d0-914f-ab2e708a41cd](https://github.com/IvarSchuyt/choices-choices-justify-your-tech-stack/assets/112855849/5ff517f9-33b5-48b1-9a78-25e24b23e364)

Ik heb in de laatste week van sprint 15 mijn tech stack gepresenteerd voor de groep. Ik kreeg als feedback dat ik wat meer uit de ogen van een contentmanager moest kijken in plaats van die van een developer. Dit ging over het onderdeel CMX.