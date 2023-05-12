# Audit

Geteste website voor de audit: [Broadcast Rental B.V.](https://www.broadcastrental.com/)

## Resultaten van PageSpeed Insights

De audit is gedaan via PageSpeed Insight. De resultaten hiervan zijn te vinden via deze [link](https://pagespeed.web.dev/analysis/https-www-broadcastrental-com/ecg7m7sdxg?form_factor=mobile).

Het eerste wat we terugkrijgen bij de analyse zijn een aantal belangrijke resultaten, en degene die naar voren komen in de oranje gebieden zijn CLS, FCP en TTFB. In de LCP mag ook wat verbetering voor komen, 2,2 seconden laadtijd.

De Speed Index is hoog met een laadtijd van 2,5 seconden.


## Metrics 

### Largest Contentful Paint (LCP)

Largest Contentful Paint (LCP) geeft het tijdstip aan waarop de grootste tekst of afbeelding is weergegeven.

Om een goede score te halen moet de LCP 2.5 maximaal 2.5 seconden zijn. Het liefst dichter bij de 0 seconden natuurlijk.

Zie foto hieronder voor een meettabel: <br>

![image](https://user-images.githubusercontent.com/64197688/233487294-2ef8fdf1-5996-494f-817a-ac1549078c14.png)

De laadtijd van de LCP is 1.2 Seconden en dat is eigenlijk best goed. 
Je ziet nog wel dat er 3 frames zijn waarbij de pagina nog niets laat zien. 

![image](https://user-images.githubusercontent.com/64197688/233491373-a67e7508-24e5-4b4f-abfa-5bd9b739a162.png)


#### Verbeterpunten voor de LCP

* Laadtijd van afbeeldingen/video's verbeteren

  * Zorg ervoor dat traag ladende elementen zo klein mogelijk zijn in bestandsgrootte.
  * Zorg dat afbeeldingen in het juiste formaat zijn opgeslagen en dat ze responsive zijn.
  * Comprimeer afbeeldingen.

* Serverreactietijd verminderen

  * Zorg voor een snelle, goed geoptimaliseerde hosting.

<hr>

### Cumulative Layout Shift (CLS) 

Cumulatieve indelingsverschuiving (CLS) meet de beweging van zichtbare elementen binnen de viewport. Dit houdt eigenlijk simpelweg in dat wanneer de pagina nog laad, dat de kans bestaat dat elementen nog eventueel kunnen verspringen. 

Een lay-outverschuiving vindt plaats telkens wanneer een zichtbaar element van positie verandert van het ene gerenderde frame naar het andere. Op deze website is er een score van 0.199 gehaald. Dit is 100 milliseconde boven de groene score. Bij het laden van de website verplaatsten sommige elementen ten opzichte van hun startpositie. Dat zorgt ervoor dat de score hoger wordt.

#### Voor het verbeteren zijn er een paar efficiënte tips:

* Zet een `width` en `height` attribuut op image en video elementen.

<hr>

### First Contentful Paint (FCP)

Eerste weergave met content (FCP) geeft de tijd aan waarbinnen de eerste tekst of afbeelding wordt weergegeven.

FCP meet hoe lang het duurt voordat de browser het eerste stuk DOM-inhoud weergeeft nadat een gebruiker naar uw pagina is genavigeerd. Afbeeldingen, niet-witte <canvas>elementen en SVG's op uw pagina worden beschouwd als DOM-inhoud; alles binnen een iframe is niet inbegrepen.

Bij de resultaten van de meting zien we dat de FCP 0,7 seconde meet. Dit is best snel, toch zijn er nog 3 frames waarbij de gebruiker nog niks kan zien.
 
* JavaScript en CSS requests optimaliseren

  * Gebruik inline CSS waar mogelijk.
  * Verkleinen (minifying) van CSS en JavaScript.

![image](https://user-images.githubusercontent.com/64197688/233487294-2ef8fdf1-5996-494f-817a-ac1549078c14.png)

#### Verbeterpunten

Deze verbeterpunten kunnen ervoor zorgen dat de FCP sneller laadt.

* De eerste reactietijd van de server verkorten.

Aangezien deze website met wordpress gebouwd is ligt een groot deel van de optimalisatie ook aan de kant van wordpress. De reactietijd kan beïnvloed worden door de plug-ins, thema's en serverspecificaties. Kies hierbij ook een goede optimalisatie plug-in of upgrade je server.

* Zorg dat de teksten zichtbaar blijven tijdens het laden van webfonten.

Gebruik de css-functie `font-display` om ervoor te zorgen dat tekst zichtbaar is voor gebruikers terwijl weblettertypen worden geladen.


### Speed Index (SI)

Speed ​​Index meet hoe snel inhoud visueel wordt weergegeven tijdens het laden van de pagina. Lighthouse legt eerst een video vast van het laden van de pagina in de browser en berekent de visuele voortgang tussen de frames.

De website doet er 2,5 seconden over. Dit is over het algemeen best snel, en volgens de maatstaf is dit een groene score.


### Total Blocking Time (TBT)

Deze metric is de enige die milisecondes hanteert en voor een snelle website te zorgen is een maximale tijd van 200 miliseconden vereist.

De website had een score van 70 ms, een groene score dus. Maar als we verder kijken naar third-party impact, dan zien we dat third-party code de main-thread voor 320 ms geblokkeerd.

* Code van derden kan van grote invloed zijn op de laadprestaties. Beperk het aantal overbodige externe providers en probeer code van derden te laden nadat je primaire pagina is geladen. 
* Bepaalde resources van derden kunnen via lazy loading worden geladen met een façade.
* Primaire threadbewerkingen minimaliseren

![image](https://user-images.githubusercontent.com/64197688/233500989-a5c93d17-dbf7-42a2-a18b-44f347a0c783.png)


## Kleine presentatie van mijn bevindingen en ideeën

<img src="https://github.com/Siem-P/performance-matters-performance-audit/assets/64197688/71a3fa52-3490-4182-8d94-0116d5a64a25" width="700">

