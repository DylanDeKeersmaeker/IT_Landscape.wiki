# Op deze wiki vind je alles over wat docker is en hoe je het gebruikt.
<img width="1367" height="250" alt="ChatGPT Image 10 mrt 2026, 14_13_24" src="https://github.com/user-attachments/assets/1cff15be-3d93-47fa-a5ae-70324c457eec" />

# **Inleiding tot Docker**

### Wat is Docker?

Docker is eigenlijk een manier om programma’s in een soort afgesloten “mini-omgeving” te laten draaien. Zo’n omgeving noemt men een container.

Normaal gezien kan een programma op de ene computer perfect werken, maar op een andere computer plots fouten geven omdat daar bijvoorbeeld:

* een andere versie van Node.js staat
* bepaalde packages ontbreken
* instellingen anders zijn
* databases anders geconfigureerd zijn

Docker lost dat probleem op door alles wat een applicatie nodig heeft samen in één container te steken. Daardoor draait die applicatie overal op exact dezelfde manier.

Je kan het vergelijken met een verhuisdoos:
alles wat de applicatie nodig heeft zit in die doos en die doos kan je gewoon meenemen naar een andere computer zonder dat er iets verandert.



# Waarom gebruiken developers Docker?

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


# Historische context

Containers bestonden eigenlijk al langer in Linux, maar ze waren vroeger vrij moeilijk om mee te werken.

In 2013 heeft Docker dat veel eenvoudiger gemaakt. Daardoor begon bijna iedereen in softwareontwikkeling Docker te gebruiken.

Voor Docker gebruikten bedrijven vaak volledige virtuele machines.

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


# Stappenplan voor de installatie van Docker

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


# Basis Dockercommando’s

> **Docker ps**

Dit commando toont alle actieve containers.
Het toont:
1. welke containers momenteel draaien
1. welke poorten gebruikt worden
1. de naam van de containers
<img width="900" height="37" alt="image" src="https://github.com/user-attachments/assets/b6790aa0-cb03-472d-a645-19a22580fbf9" />

***

> **docker logs -f 'ContainerName'**

Dit commando toont de live logs van een container.

<img width="1188" height="415" alt="image" src="https://github.com/user-attachments/assets/8dd7e277-8ec8-4248-99e3-4d353779cac2" />

***

> **docker stop 'ContainerName'**

Dit commando stopt een actieve container.
Dit is een handig commando wanneer je een container niet meer nodig hebt.

<img width="545" height="52" alt="image" src="https://github.com/user-attachments/assets/89368e4a-ddfe-4d34-975e-123862d2728e" />

# Dockerfile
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

Docker Compose is een hulpmiddel van Docker waarmee je meerdere containers tegelijk kan starten en beheren.

Bij een gewone Dockerfile maak je meestal één container.
Maar bij echte projecten heb je vaak meerdere onderdelen, bijvoorbeeld:

* een website
* een backend
* een database

In plaats van die containers één voor één manueel te starten, zet je alles samen in één bestand: docker-compose.yml.

Daarna kan je alles starten met één commando:

> **docker compose up**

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

Uitleg van het bestand:

**Services:**

Hieronder komen alle containers die Docker Compose moet aanmaken.

In dit voorbeeld is er maar één service: website

**website:**

Dit is de naam van de service/container. Die naam kan je zelf kiezen. Hier gebruik ik 'website' omdat de container een website toont.

**build: .**

Dit zegt tegen Docker Compose dat het de Dockerfile uit de huidige map moet gebruiken.

De . betekent:

“gebruik de huidige map”

Docker gaat dus automatisch jouw Dockerfile lezen en daarmee een image bouwen.

**ports: - "8080:80"**

Hier worden poorten gekoppeld tussen jouw computer en de container.

* 8080 = poort van jouw computer
* 80 = poort binnen de container

Dus wanneer je naar _**http://localhost:8080**_ gaat, kom je terecht op de website die draait binnen de container.