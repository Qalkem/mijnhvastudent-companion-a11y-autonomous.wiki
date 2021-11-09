Rapportage webtoegankelijkheid-test voor MijnHvA Companion
Datum webtoegankelijkheid-test: 25/10/2021

Webtoegankelijkheid-test uitgevoerd door: Shauri, Jean en Boudewijn

Schermafbeelding 2021-11-03 om 12 42 37

📚 Inhoudsopgave
Samenvatting
Achtergrond bij de evaluatie
Afbakening
Beoordelaars
Beoordelingsproces
Testresultaten en aanbevelingen
Referenties
Bijlagen
Licentie
✅ Samenvatting
Dit rapport beschrijft in hoeverre de website MijnHvA Compannion overeenstemt met de Web Content Accessibility Guidelines (WCAG) van het W3C. Na de achtergrondinformatie en afbakening van de test worden beoordelaars, beoordelingsproces en testresulltaten beschreven.

Conslusie van deze test luidt dat de MijnHvA Companion App bijna voldoet aan de WCAG 2.1 op niveau AAA, Behalve op de appearance, animation, controls en color contrast. Bij de appearance moet er nog goed gekeken worden naar de proximity bij de FAQ. Hier kan een een gebruiker met een minder visueel zicht de tekst hiervan minder of niet goed lezen. Niet al onze animation hebben de prefers/reduced/motion media query. Bij het tabben van de site kwamen we ook op 1 probleem uit, tijdens het tabben leest de screenreader de mobile nav voor terwijl die niet zichtbaar is. Verder was ons kleur contrast ook niet optimaal, ons witte achtergrond met de grijze tekst geeft geen goede contrast. Gedetailleerde resultaten en aanbevelingen zijn verderop in dit document beschikbaar en in de referenties vindt u bronnen voor eventuele vervolgstudie. Wij stellen feedback op deze evaluatie zeer op prijs.

🖼️ Achtergrond bij de evaluatie
De webtoegankelijkheid-test vereist een combinatie van semi-geautomatiseerde en handmatig uitgevoerde evaluatie tools door een ervaren beoordelaar. De beoordelingsresultaten in dit rapport zijn gebaseerd op een beoordeling welke is uitgevoerd op 25/10/2021. De website kan ondertussen aangepast zijn.

📦 Afbakening
MijnHvA Companion Welkomspagina
De welkomspagina heeft als doel informatie op een overzichtelijke en duidelijke manier te laten zien. Hierbij wordt gebruik gemaakt van verschillende doelgroepen die zijn opgedeeld in een primaire en secundaire doelgroep. namelijk: studenten, docenten en ondersteuners.

Base URL van de website
https://mijnhva.student.fdnd.nl

Lijst met URLs die in de beoordeling meegenomen zijn
https://mijnhva.student.fdnd.nl

Datum beoordeling
Eerste beoordeling: 01-11-2021

Tweede beoordeling: 04-11-2021

Taal(en) van de website
Nederlands

📋 Beoordelaars
Naam van de beoordelaar(s)
Obe van der Klei

Organisatie van de beoordelaar(s)
Ontwikkelteam MijnHvA

Contactinformatie van de beoordelaar(s)
o.j.van.der.klei@hva.nl

Expertisegebied van de beoordelaar(s)
Product Owner

Niveau van natuurlijke talen waarin de beoordelaar(s) communiceert/communiceren
Standaardnederlands

💻 Beoordelingsproces
WCAG 2.1 Niveau
Het WCAG 2.1 Niveau AAA wordt gezien als uitgangspunt voor het toegankelijkheids niveau van de website.

Gebruikte beoordeling en evaluatie tools
Lighthouse versie: 100.0.0.0

NVDA versie 2021.2

Color contrast versie 3.1.4

HTML Validator (w3) versie 1.3

Handmatige tests en tools
The straw test

Test om te kijken of een mens met beperkt zicht de tekst op een website goed kan lezen.

⚡ Testresultaten en aanbevelingen
Onze website is dichtbij aan voldoen van het niveau AAA van de WCAG 2.1 classificering. Dit komt door een aantal ontoegankelijke punten die opgelost moeten worden, zoals bijvoorbeeld het navigeren over de pagina met een toetsenbord.

# 💪 Sterke punten
Goed organiseren(Jean)

👓 Screenreaders
Wij hebben de welkomspagina uitvoerig getest met screenreaders. Dit hebben wij gedaan door het apple voiceover programma te gebruiken. Dit programma hebben wij tijdens het testen aangezet en vervolgens onze ogen dicht gedaan. Het was ontzettend raar om zo over een pagina heen te gaan, maar het voiceover programma deed het verassend goed op onze website, hij haperde nergens en liep nergens vast.

🎨 Kleurcontrast
Wij hebben bij de welkomspagina geprobeerd om een zo goed mogelijk kleurencontrast te creëren. Zo als in onderstaande foto te zien is is dit goed gelukt. Wij hebben met kleurconstrast de hoogst haalbare score behaald.

Kleurcontrast test resultaat
🏠 Lighthouse
Wij hebben bij de welkomspagina twee keer een lighthouse toegankelijkheids test gedaan. Zie onderstaande foto's. Hier kwam de eerste keer een score van 76 uit. Wij hebben aan de hand van de commentaren van lighthouse de website aangepast, een voorbeeld hiervan was het toevoegen van alt tags op onze afbeeldingen. Vervolgens hadden wij een score van 100.

Eerste lighthouse check
Schermafbeelding 2021-10-27 om 12 18 08
Tweede lighthouse check
Schermafbeelding 2021-10-27 om 15 14 34
🚧 Ontoegankelijke punten
De welkomspagina van MijnHvA Companion heeft een aantal ontoegankelijke punten, deze zijn als volgt:

Het is niet goed mogelijk om over de pagina heen te navigeren d.m.v de tab toets.

De lengte van de tekst bij de veelgestelde vragen is te lang, hierdoor is het voor mensen met verminderd zicht erg lastig om de tekst goed te kunnen lezen.

Screenreaders lezen ook het mobiele navigatie menu voor, terwijl deze niet zichtbaar is, hierdoor is het mogelijk dat iemand zijn oriëntatie op de pagina verliest.

# 🙎 Checklist
Content
Global code
Keyboard
Images
Headings
Lists
Controls
Tables
Forms
Media
Video
Audio
Appearance
Animation
Color contrast
Mobile and touch
Resultaten Usability test
Tot onze grote spijt was het bezoek aan het usability lab voor ons geen toegevoegde waarde. Dit komt doordat het usability lab draait op verouderde browsers. Onze website is met bepaalde 'nieuwe' css properties gemaakt, zoals grid, hierdoor was het niet mogelijk om onze website in het usability lab te testen, omdat onze website door de gebruikte browser dan volledig uitelkaar werd getrokken.

Referenties
Referenties welke gebruikt zijn bij de webtoegankelijkheid-test. Deze referenties zijn allen in het Engels:

Overzicht en introductie van de Web Content Accessibility Guidelines (WCAG)
De complete Web Content Accessibility Guidelines 2.1 (WCAG)
Technieken voor WCAG 2.1
Bronnen voor beoordeling van webtoegankelijkheidsevaluatie
Informatie over het gebruik van gecombineerde expertise voor het evalueren van webtoegankelijkheid
A11Y Project Checklist
Color Contrast Checker
Screenreader Chrome
Licentie
GNU GPL V3

This work is licensed under GNU GPLv3.

About
Accessible maken van de Companion app van mijnHvA Student voor alle gebruikers. https://mijnhva.student.fdnd.nl/

Topics
Resources
 Readme
License
 GPL-3.0 License
Releases
No releases published
Create a new release
Packages
No packages published
Publish your first package
© 2021 GitHub, Inc.
Terms
Privacy
Security
Status
Docs
Contact GitHub
Pricing
API
Training
Blog
About

