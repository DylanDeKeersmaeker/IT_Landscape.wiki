# IT Landscape eindopdracht

In deze wiki documenteer ik mijn opdrachten rond Docker, WordPress, MongoDB en CI/CD pipelines.

<img width="1367" height="250" alt="ChatGPT Image 10 mrt 2026, 14_13_24" src="https://github.com/user-attachments/assets/1cff15be-3d93-47fa-a5ae-70324c457eec" />

# Inleiding tot Docker

## Wat is Docker?

Docker is eigenlijk een manier om programma’s in een soort afgesloten “mini-omgeving” te laten draaien. Zo’n omgeving noemt men een container.

Normaal gezien kan een programma op de ene computer perfect werken, maar op een andere computer plots fouten geven omdat daar bijvoorbeeld:

* een andere versie van Node.js staat
* bepaalde packages ontbreken
* instellingen anders zijn
* databases anders geconfigureerd zijn

Docker lost dat probleem op door alles wat een applicatie nodig heeft samen in één container te steken. Daardoor draait die applicatie overal op exact dezelfde manier.

Je kan het vergelijken met een verhuisdoos:
alles wat de applicatie nodig heeft zit in die doos en die doos kan je gewoon meenemen naar een andere computer zonder dat er iets verandert.



## Waarom gebruiken developers Docker?

Docker wordt vooral gebruikt omdat het enorm veel tijd en frustratie bespaart.

Zonder Docker moet iedereen op een team vaak handmatig:

* software installeren
* versies juist zetten
* databases configureren
* dependencies downloaden

Met Docker hoeft dat bijna niet meer.
Je downloadt gewoon de containers en alles werkt meteen.

Dit is heel handig bij:

* groepswerken
* backend projecten
* webdevelopment
* testing
* servers
* cloud deployments

Bijvoorbeeld:

Een backendproject kan lokaal perfect werken op jouw laptop, maar totaal crashen op die van je teamgenoot. Met Docker draait het bij iedereen identiek.


## Historische context

Containers bestonden eigenlijk al langer in Linux, maar ze waren vroeger vrij moeilijk om mee te werken. In 2013 heeft Docker dat veel eenvoudiger gemaakt. Daardoor begon bijna iedereen in softwareontwikkeling Docker te gebruiken. Voor Docker gebruikten bedrijven vaak volledige virtuele machines.

Dat werkte wel, maar had nadelen:

* zwaar
* traag
* veel RAM-gebruik
* volledige besturingssystemen nodig

Docker-containers zijn veel lichter omdat ze dezelfde kernel delen van het besturingssysteem.

Daardoor:

* starten containers veel sneller op
* gebruiken ze minder resources
* kan je er veel meer tegelijk draaien

Vandaag wordt Docker overal gebruikt:

* cloud servers
* DevOps
* CI/CD pipelines
* webapps
* microservices
* databases
* backend APIs

Zelfs grote bedrijven zoals Netflix, Spotify en Google gebruiken containertechnologie.


## Stappenplan voor de installatie van Docker

### Stap 1: Docker Desktop downloaden
Ga naar: https://www.docker.com/products/docker-desktop/

En download daar de versie voor jouw besturingssysteem.

<img width="700" height="494" alt="image" src="https://github.com/user-attachments/assets/3f0a2b05-3421-46fc-84dc-2107b0c8f24e" />

### Stap 2: Installeren
Open het installatiebestand en klik gewoon op 'ok'.

<img width="338" height="258" alt="image" src="https://github.com/user-attachments/assets/81f492b0-e218-41c1-a58b-68c7e6a56782" />

### Stap 3: Docker starten
Open Docker Desktop.

<img width="550" height="497" alt="image" src="https://github.com/user-attachments/assets/3a4b35fb-8776-4545-a8e9-1345d6720b90" />


## Basis Dockercommando’s

```Docker ps```

Dit commando toont alle actieve containers.
Het toont:
1. welke containers momenteel draaien
1. welke poorten gebruikt worden
1. de naam van de containers
<img width="900" height="37" alt="image" src="https://github.com/user-attachments/assets/b6790aa0-cb03-472d-a645-19a22580fbf9" />

***

```docker logs -f 'ContainerName'```

Dit commando toont de live logs van een container.

<img width="1188" height="415" alt="image" src="https://github.com/user-attachments/assets/8dd7e277-8ec8-4248-99e3-4d353779cac2" />

***

```docker stop 'ContainerName'```

Dit commando stopt een actieve container.
Dit is een handig commando wanneer je een container niet meer nodig hebt.

<img width="545" height="52" alt="image" src="https://github.com/user-attachments/assets/89368e4a-ddfe-4d34-975e-123862d2728e" />

## Dockerfile
### Wat is een Dockerfile?

Een Dockerfile is een tekstbestand met instructies waarmee Docker automatisch een image kan bouwen.

Hierin staat:

* welke basisimage gebruikt wordt
* welke bestanden gekopieerd worden
* welke dependencies geïnstalleerd worden
* welk commando gestart moet worden

### voorbeeld van een Dockerfile:

<img width="457" height="131" alt="image" src="https://github.com/user-attachments/assets/87423ac5-7e7a-4496-9b24-fd2f3d296a5e" />

* FROM nginx:alpine - Deze lijn zegt welke basis Docker moet gebruiken om de container te maken. Hier wordt NGINX gebruikt, een programma dat websites kan tonen in de browser. Alpine is een kleine en lichte versie van Linux, waardoor de container minder opslagruimte gebruikt en sneller opstart.

* COPY index.html /usr/share/nginx/html/index.html - Kopieert het bestand index.html naar de webmap van NGINX binnen de container. Daardoor kan de website weergegeven worden wanneer de container draait.

* EXPOSE 80 - Geeft aan dat de container poort 80 gebruikt. Poort 80 is de standaardpoort voor websites en HTTP-verkeer.

# Docker Compose
## Wat is Docker Compose?

Docker Compose is een hulpmiddel van Docker waarmee je meerdere containers tegelijk kan starten en beheren.

Bij een gewone Dockerfile maak je meestal één container.
Maar bij echte projecten heb je vaak meerdere onderdelen, bijvoorbeeld:

* een website
* een backend
* een database

In plaats van die containers één voor één manueel te starten, zet je alles samen in één bestand: docker-compose.yml.

Daarna kan je alles starten met één commando:

```docker compose up```

Docker Compose zorgt dan zelf voor:

* containers aanmaken
* netwerk tussen containers maken
* poorten koppelen
* instellingen doorgeven
* services samen opstarten

## Waarvoor wordt Docker Compose gebruikt?

Docker Compose wordt vooral gebruikt bij projecten die uit meerdere onderdelen bestaan.

Bijvoorbeeld:

Een webshop kan bestaan uit:

* een frontend waar de gebruiker op kijkt
* een backend die de logica verwerkt
* een database waarin gegevens opgeslagen worden

Zonder Docker Compose moet je al die onderdelen apart starten. Met Docker Compose beschrijf je alles in één bestand waardoor het veel overzichtelijker wordt.

## Voorbeeld van een Docker Compose bestand:

<img width="217" height="106" alt="image" src="https://github.com/user-attachments/assets/17c95293-180b-4e74-84d1-ec1a6d47aa9f" />

## Uitleg van het bestand:

**Services:**

Hieronder komen alle containers die Docker Compose moet aanmaken.

In dit voorbeeld is er maar één service: website

**website:**

Dit is de naam van de service/container. Die naam kan je zelf kiezen. Hier gebruik ik 'website' omdat de container een website toont.

**build: .**

Dit zegt tegen Docker Compose dat het de Dockerfile uit de huidige map moet gebruiken.

De . betekent: “gebruik de huidige map”

Docker gaat dus automatisch jouw Dockerfile lezen en daarmee een image bouwen.

**ports: - "8080:80"**

Hier worden poorten gekoppeld tussen jouw computer en de container.

* 8080 = poort van jouw computer
* 80 = poort binnen de container

Dus wanneer je naar _**http://localhost:8080**_ gaat, kom je terecht op de website die draait binnen de container.



<img width="1367" height="250" alt="CMS banner" src="https://github.com/user-attachments/assets/e8fe8fea-9869-4c1b-88e9-814e2fdf3e09" />

# CMS: WordPress met Docker
## Inleiding tot wordpress
Voor deze opdracht heb ik gekozen voor WordPress.

WordPress is een CMS waarmee je websites kan maken en beheren zonder dat je alles zelf vanaf nul moet programmeren. Je kan pagina’s aanmaken, thema’s installeren en plugins toevoegen via een dashboard.

Ik heb WordPress gekozen omdat het veel gebruikt wordt, makkelijk te installeren is via Docker en geschikt is om een CV-pagina als website te maken.

WordPress gebruikt PHP als programmeertaal en heeft een database nodig, meestal MySQL. In deze opdracht worden daarom twee containers gebruikt: één WordPress-container en één MySQL-container.

## Projectmap aanmaken

Ik heb eerst een aparte projectmap aangemaakt voor mijn CMS-opdracht.

<img width="327" height="151" alt="image" src="https://github.com/user-attachments/assets/df313129-1053-427d-ba27-d33fe8b6665e" />

In deze map staat het bestand `docker-compose.yml`. In dat bestand staat de configuratie om WordPress en MySQL via Docker op te starten.

## Docker Compose configuratie

Voor WordPress heb ik Docker Compose gebruikt. WordPress heeft namelijk een database nodig om pagina’s, gebruikers en instellingen op te slaan.

Daarom gebruik ik twee containers:

- `wordpress`: deze container draait de WordPress website
- `database`: deze container draait MySQL

De WordPress-container wordt bereikbaar via poort 8080 op mijn computer. De MySQL-container bewaart alle gegevens van de website.

Hieronder staat mijn Docker Compose configuratie:

<img width="387" height="586" alt="image" src="https://github.com/user-attachments/assets/ceb04462-8b4e-427e-9163-2b0fdf2d07b7" />

## WordPress opstarten

Ik heb WordPress gestart met het volgende commando:

```docker compose up -d```

<img width="1467" height="243" alt="image" src="https://github.com/user-attachments/assets/bbc66800-ca6a-4924-9c3f-05805a14eaa3" />

De optie -d betekent dat de containers op de achtergrond blijven draaien.

Daarna heb ik gecontroleerd of de containers actief waren met:

```docker ps```

<img width="1900" height="111" alt="image" src="https://github.com/user-attachments/assets/e8f2e492-5ba7-4ded-b03e-bb80c064592a" />

Hierbij waren twee containers zichtbaar:

* de WordPress-container
* de MySQL-container

## WordPress openen

Na het starten van de containers kon ik WordPress openen via: http://localhost:8080.

<img width="350" height="494" alt="image" src="https://github.com/user-attachments/assets/d38f87d4-0b08-4474-b2d3-f308b76f9d93" />

Daarna verscheen de installatiepagina van WordPress.

## WordPress installatie

Tijdens de installatie heb ik een sitenaam, gebruikersnaam, wachtwoord en e-mailadres ingesteld.

Als sitenaam heb ik gekozen voor `Dylan CV`, omdat ik mijn CMS gebruik om een websiteversie van mijn CV te maken.

<img width="450" height="432" alt="image" src="https://github.com/user-attachments/assets/44d2b74a-88dc-405d-b69f-1f90cacaa7a8" />

Na de installatie kwam ik terecht in het WordPress dashboard.

<img width="900" height="416" alt="image" src="https://github.com/user-attachments/assets/38ec53f9-afd0-4a81-a2f3-fbb2801c90cf" />


## Custom thema toevoegen

Om mijn CV-pagina er beter te laten uitzien heb ik een extra thema geïnstalleerd.

<img width="900" height="439" alt="image" src="https://github.com/user-attachments/assets/0041c690-1ea4-4313-90ca-dbf09089d860" />

Ik heb gekozen voor het thema `Astra`, omdat dit thema licht, modern en eenvoudig aan te passen is.

Dit toont ook een sterkte van WordPress: je kan via het dashboard snel het uiterlijk van je website aanpassen zonder zelf alles te programmeren.

<img width="900" height="439" alt="image" src="https://github.com/user-attachments/assets/65d1c86b-822d-4892-ae97-b067fe350504" />

## CV-pagina opbouwen met WordPress blocks

Om mijn CV-pagina overzichtelijker en professioneler te maken heb ik gebruik gemaakt van verschillende WordPress blocks.

Ik heb onder andere een profielfoto toegevoegd met behulp van het `Image` block in WordPress. Hierdoor kon ik eenvoudig een afbeelding uploaden en correct plaatsen binnen de layout van mijn pagina.

Dit toont een sterkte van WordPress, omdat media zoals afbeeldingen gemakkelijk toegevoegd en aangepast kunnen worden zonder zelf HTML of CSS te schrijven.

<img width="671" height="326" alt="Schermafbeelding 2026-05-28 192014" src="https://github.com/user-attachments/assets/a279df67-c6b6-4876-81cf-daa438e54aa0" />

Daarnaast heb ik de pagina opgesplitst in meerdere kolommen en secties om een duidelijkere structuur te creëren.

Ik heb ook gebruik gemaakt van `Stack` blocks zodat onderdelen zoals titels en tekst mooi samen blijven staan. Hierdoor blijft de layout consistenter en beter leesbaar, zowel op desktop als op kleinere schermen.

<img width="1000" height="551" alt="image" src="https://github.com/user-attachments/assets/1beafe43-f89f-4910-8bd0-8a7ffd8511c6" />

## Eindresultaat — bovenste deel cv

<img width="1052" height="352" alt="image" src="https://github.com/user-attachments/assets/8a0cf4be-c341-4dea-b620-2fe915e01fec" />

## Eindresultaat — onderste deel cv

<img width="676" height="737" alt="image" src="https://github.com/user-attachments/assets/fea38a46-79a9-4cc5-b4a7-851e9bc3898a" />



<img width="1367" height="250" alt="mongoDB banner" src="https://github.com/user-attachments/assets/aa93d413-89ca-453a-b224-f83ad79dc662" />

# MongoDB met Docker Compose

## Inleiding tot MongoDB

MongoDB is een NoSQL database. In tegenstelling tot een klassieke relationele database werkt MongoDB niet met tabellen en rijen, maar met documenten.

Die documenten lijken sterk op JSON. Daardoor voelt MongoDB natuurlijker aan bij moderne webapplicaties, omdat veel applicaties ook met JSON-data werken.

Een voorbeeld van een MongoDB-document:

```
{
  "naam": "Dylan De Keersmaeker",
  "opleiding": "Graduaat Programmeren",
  "vaardigheden": ["Docker", "MongoDB", "GitHub"]
}
```

## Voordelen van een NoSQL database

MongoDB heeft verschillende voordelen:

* flexibel datamodel
* geschikt voor JSON-achtige data
* makkelijk uitbreidbaar
* handig voor moderne webapplicaties
* goed bruikbaar bij grote hoeveelheden data
* schaalbaar over meerdere servers

Bij een relationele database moet de structuur vaak vooraf heel duidelijk vastliggen. Bij MongoDB is dat flexibeler, omdat documenten niet allemaal exact dezelfde structuur moeten hebben.

## Praktische toepassingen van MongoDB

MongoDB wordt vaak gebruikt voor:

* webapplicaties
* gebruikersprofielen
* productcatalogussen
* logs
* dashboards
* mobiele applicaties
* applicaties met snel veranderende data

## Installatie via Docker Compose

Voor deze opdracht heb ik MongoDB gestart met Docker Compose.

Daarnaast heb ik ook mongo-express toegevoegd. Dit is een webinterface waarmee je MongoDB kan beheren via de browser.

Mijn setup bestaat uit twee containers:

- `mongodb`: de MongoDB database

- `mongo-express`: beheersoftware voor MongoDB

<img width="458" height="630" alt="image" src="https://github.com/user-attachments/assets/c5b05559-9108-42ff-886a-bf5b5f67891b" />

## MongoDB starten

Ik heb de containers gestart met:

```docker compose up -d _(zie afbeelding 1 hieronder)_```

De optie -d zorgt ervoor dat de containers op de achtergrond blijven draaien.

Daarna heb ik gecontroleerd of beide containers actief waren met:

```docker ps _(zie afbeelding 2 hieronder)_```

<img width="1911" height="218" alt="image" src="https://github.com/user-attachments/assets/e7654ac8-457c-4b72-b374-9e7f4143c2ae" />

<img width="1883" height="137" alt="image" src="https://github.com/user-attachments/assets/36767123-f73a-462e-acd4-68c0c8356f5a" />

## MongoDB beheren met mongo-express

Na het starten van de containers kon ik mongo-express openen via: http://localhost:8081

Daarna kon ik inloggen met de ingestelde gebruikersnaam en wachtwoord.

<img width="1012" height="852" alt="image" src="https://github.com/user-attachments/assets/00463799-1683-4cea-8a5b-3e25732452fa" />

Via mongo-express heb ik een database aangemaakt met de naam: schooldb

Daarin heb ik een collection aangemaakt: studenten

<img width="971" height="482" alt="image" src="https://github.com/user-attachments/assets/10cf4b0e-c652-470d-8269-f80a3646d0f2" />

Daarna heb ik een document toegevoegd met informatie over mezelf (zie screenshots hieronder).

<img width="496" height="405" alt="image" src="https://github.com/user-attachments/assets/a6e4a476-0764-414c-ad5f-7294405cf40f" />

<img width="960" height="297" alt="image" src="https://github.com/user-attachments/assets/7431c87f-486b-4ed6-b0cf-5b83059c57f2" />

## MongoDB beheren via Dockercommando’s

Ik heb ook enkele Dockercommando’s gebruikt om mijn MongoDB-container te beheren.

Actieve containers bekijken:

```docker ps```

Container stoppen:

```docker stop mongodb_container```

Container opnieuw starten:

```docker start mongodb_container```

MongoDB shell openen:

```docker exec -it mongodb_container mongosh -u admin -p admin123```

In de MongoDB shell kan ik dan bijvoorbeeld databases en collections bekijken:

```js
show dbs
use schooldb
show collections
db.studenten.find()
```

<img width="1886" height="950" alt="image" src="https://github.com/user-attachments/assets/89f1bd30-31d3-4167-8e78-0694e4481ea9" />

## Persistente opslag met Docker volumes

In mijn Docker Compose bestand gebruik ik een volume:

```js
volumes:
    - mongo_data:/data/db
```

Dit volume zorgt ervoor dat de data van MongoDB bewaard blijft, ook wanneer de container gestopt of opnieuw aangemaakt wordt.

Zonder volume zou de data verloren kunnen gaan wanneer de container verwijderd wordt.

Ik kan de volumes bekijken met:

```docker volume ls```

<img width="1062" height="162" alt="image" src="https://github.com/user-attachments/assets/4ee29a11-0183-46e5-98d2-b1369d18ed4e" />

Belangrijk: wanneer je dit commando gebruikt blijven volumes behouden:

```docker compose down```

Maar wanneer je dit gebruikt worden volumes verwijderd:

```docker compose down -v```

Daarom moet je voorzichtig zijn met -v want daarmee kan je ook je databasegegevens verwijderen.

## Back-up maken

Voor beheer is het ook belangrijk dat er een back-up gemaakt kan worden.

Ik heb een back-up gemaakt met mongodump met dit commando:

```docker exec mongodb_container mongodump --username admin --password admin123 --authenticationDatabase admin --db schooldb --archive=/tmp/schooldb.archive```

Daarna heb ik de back-up uit de container gekopieerd naar mijn computer:

```docker cp mongodb_container:/tmp/schooldb.archive ./schooldb.archive```

<img width="1893" height="272" alt="image" src="https://github.com/user-attachments/assets/703ef701-317a-495c-9eb2-b15dfeb41289" />

## Schaalbaarheid

MongoDB is geschikt voor schaalbare toepassingen. Bij grotere projecten kan MongoDB gebruikt worden met replica sets of sharding.

Replica sets zorgen voor meerdere kopieën van de database waardoor de database betrouwbaarder wordt.

Sharding verdeelt data over meerdere servers waardoor MongoDB beter kan omgaan met grote hoeveelheden data.

Voor deze opdracht gebruik ik één MongoDB-container omdat dit voldoende is voor een lokale demo.



<img width="1367" height="250" alt="CI CD banner" src="https://github.com/user-attachments/assets/5c46f88c-1558-4f99-a19b-67028df2d227" />

# CI/CD Pipeline met GitHub Actions

## Wat is CI/CD?

CI/CD staat voor Continuous Integration en Continuous Deployment. Continuous Integration betekent dat code automatisch gecontroleerd, gebouwd of getest wordt wanneer wijzigingen naar een repository worden gepusht. Continuous Deployment betekent dat een nieuwe versie van een applicatie automatisch gebouwd en gepubliceerd wordt nadat de pipeline succesvol uitgevoerd is. Door CI/CD te gebruiken wordt het ontwikkelproces sneller, betrouwbaarder en minder foutgevoelig.

## Voordelen van CI/CD

* Automatisering van repetitieve taken
* Snellere oplevering van nieuwe versies
* Minder menselijke fouten
* Duidelijk overzicht van builds en deployments
* Eenvoudig samenwerken binnen een team

## Applicatie aanmaken

Voor deze opdracht heb ik een eenvoudige webapplicatie gemaakt bestaande uit een HTML-bestand en een Dockerfile.

De HTML-pagina wordt later automatisch verpakt in een Docker image via GitHub Actions.

<img width="870" height="377" alt="image" src="https://github.com/user-attachments/assets/d427509a-00d1-4818-8af3-64a1228e7918" />

## Dockerfile

Om van mijn applicatie een Docker image te maken heb ik een Dockerfile aangemaakt.

Deze Dockerfile gebruikt NGINX als basisimage en kopieert mijn HTML-pagina naar de standaard webmap van NGINX.

<img width="655" height="161" alt="image" src="https://github.com/user-attachments/assets/b9a89325-8c25-4c27-baff-e91c22ac881c" />

## Code publiceren naar GitHub

Nadat de applicatie klaar was heb ik de bestanden gepubliceerd naar een GitHub repository.

Vanuit deze repository zal GitHub Actions later automatisch de Docker image bouwen en publiceren.

<img width="898" height="517" alt="image" src="https://github.com/user-attachments/assets/e8d2d852-f95b-4195-88f5-4dd98e7a256d" />

## GitHub Actions Workflow

Om het buildproces te automatiseren heb ik een GitHub Actions workflow aangemaakt.

De workflow bevindt zich in:

```txt
.github/workflows/docker-publish.yml
```

Wanneer er een wijziging naar de main-branch wordt gepusht, start deze workflow automatisch.

De workflow:

1. Haalt de code op uit de repository
1. Logt in op GitHub Container Registry (GHCR)
1. Bouwt een Docker image
1. Publiceert deze image automatisch naar GitHub Packages

<img width="731" height="688" alt="image" src="https://github.com/user-attachments/assets/a239d423-cff3-499f-b069-bea1ac286153" />

## Eerste uitvoering van de pipeline

Na het pushen van de workflow werd GitHub Actions automatisch gestart.

De workflow bouwde succesvol een Docker image en publiceerde deze naar GitHub Packages.

De succesvolle uitvoering is zichtbaar aan de groene status in GitHub Actions.

<img width="1300" height="406" alt="image" src="https://github.com/user-attachments/assets/9c5c45cd-b9b2-4276-996e-4ba69cfb92c2" />

## Docker image gepubliceerd naar GitHub Packages

Na een succesvolle workflow werd automatisch een Docker image aangemaakt en gepubliceerd naar GitHub Packages.

Hierdoor is de image beschikbaar buiten mijn lokale computer en kan deze later opnieuw gebruikt worden.

<img width="937" height="610" alt="image" src="https://github.com/user-attachments/assets/815d68c3-330a-4b05-b211-47aeee4036d8" />

## Wijziging aan de applicatie

Om te testen of de pipeline automatisch opnieuw uitgevoerd wordt, heb ik een wijziging gemaakt aan het bestand index.html.

Deze wijziging werd daarna opnieuw naar GitHub gepusht.

<img width="678" height="387" alt="image" src="https://github.com/user-attachments/assets/6396b5aa-49b8-4c54-a97f-d173f2ec223c" />

## Automatische heruitvoering van de pipeline

Na het pushen van de wijziging werd GitHub Actions automatisch opnieuw gestart.

Er werd een nieuwe workflow uitgevoerd en een nieuwe versie van de Docker image gepubliceerd.

Dit toont aan dat de CI/CD pipeline correct reageert op wijzigingen in de repository.

<img width="1230" height="311" alt="image" src="https://github.com/user-attachments/assets/c3c3696a-66de-493e-b243-9f8b3c1754d3" />

## Conclusie

Met behulp van GitHub Actions heb ik een eenvoudige CI/CD pipeline opgezet.

Wanneer bestanden in de repository aangepast worden, wordt automatisch een nieuwe Docker image gebouwd en gepubliceerd naar GitHub Packages.

Hierdoor verloopt het build- en publicatieproces volledig automatisch, wat tijd bespaart en de kans op fouten vermindert.
