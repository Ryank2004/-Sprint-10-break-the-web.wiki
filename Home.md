## Uitleg

Onderzoek met een groepje onderstaande features. Dat betekent uitvogelen wat het voor impact heeft op de sites die je kent en normaal gebruikt. Kies verschillende sites in je directe omgeving: van je werkgever, lokale vereniging of de cafetaria om de hoek.

Zoek uit hoe je de feature kan testen. Onderzoek de problemen, cijfers en/of meningen. Bedenk ook hoe je de problemen zou kunnen oplossen. Documenteer je bevindingen en geef een presentatie.

Features

[Performance test & Internet snelheid](https://github.com/Ryank2004/-Sprint-9-break-the-web/wiki/Home/_edit#performance-test---internet-snelheid)<br>
[Afbeeldingen](https://github.com/Ryank2004/-Sprint-9-break-the-web/wiki/Home/_edit#afbeeldingen)<br>
[Custom fonts/icon fonts](https://github.com/Ryank2004/-Sprint-9-break-the-web/wiki/Home/_edit#custom-fontsicon-fonts)<br>
[Kleur & kleurenblindheid](https://github.com/Ryank2004/-Sprint-9-break-the-web/wiki/Home/_edit#kleur--kleurenblindheid)<br>
[Muis/Trackpad](https://github.com/Ryank2004/-Sprint-9-break-the-web/wiki/Home/_edit#muistrackpad)<br>
[JavaScript (volledig)](https://github.com/Ryank2004/-Sprint-9-break-the-web/wiki/Home/_edit#javascript-volledig)<br>
[Content/Ad blockers](https://github.com/Ryank2004/-Sprint-9-break-the-web/wiki/Home/_edit#contentad-blockers)<br>

## Aanpak

Ik werk samen met Koen en Lesley. We gaan gezamenlijk de feature "performance test & Internet snelheid" doen. Ik doe zelf "kleur & kleurblindheid" en "Muis/Trackpad". Ik laat alles zien in de ReadMe en leg hier alles uitgebreid uit.

## Performance & Internet snelheid

Ik gebruik de lighthouse performance test voor de website. Ik test desktop en mobiel.

### Desktop:

<img width="500" alt="Screenshot 2024-04-15 at 17 19 36" src="https://github.com/Ryank2004/-Sprint-9-break-the-web/assets/25478764/3e371c61-ba7a-4fd3-b0cd-ae6bdac02a42">

### Mobiel:
<img width="500" alt="Screenshot 2024-04-15 at 17 20 43" src="https://github.com/Ryank2004/-Sprint-9-break-the-web/assets/25478764/8febb2a6-5584-4eda-ad4b-81bb7af59448">
<br>

Bij de desktop variant scoort de website redelijk hoog. Alleen is de speed index erg lang. Dit komt doordat ze een video als achtergrond gebruiken in hoge kwaliteit. Dat kan je hierdoor zien:

<img width="339" alt="Screenshot 2024-04-16 at 13 55 54" src="https://github.com/Ryank2004/-Sprint-9-break-the-web/assets/25478764/fa40e9e1-b2dd-45bd-b496-738b63769981">

Mijn laptop is heel snel waardoor dit niet super veel effect heeft op de laadtijd. Voor mobiel is het net anders.
Als ik de lighthouse test uitvoer voor mobiel komt er een veel lagere score uit.
Dit komt dan ook door dezelfde reden en dat een mobieltje gewoon niet zoveel aankan als een laptop.
Wat me ook is opgevallen is dat de website is gemaakt met WordPress. Bij het gebruik van templates en dergelijke kan je website ook een stuk trager worden.


## Kleur & Kleurenblindheid

Om de website te testen voor mensen met kleurenblindheid moet ik zelf kijken of de website te begrijpen is op het gebied van informatie en navigatie als de kleuren uit staan.
Ik heb die website url ingevoerd bij een website die de kleuren weghaalt. Dat ziet er dan zo uit:

<img width="500" alt="Screenshot 2024-04-16 at 14 02 49" src="https://github.com/Ryank2004/-Sprint-9-break-the-web/assets/25478764/bb6ec4e0-e34b-4b47-9d42-914d0338e2b9">

Ik heb de gehele website bekeken en alles klopt. Hun huisstijl is veel witruimte en rode tekst. Deze rode tekst veranderd dan in een donkergrijs, waardoor het bijna hetzelfde is. Dit geld ook voor de buttons.

## Muis & Trackpad

Bij deze test kijk ik of de website kan gebruikt worden door iemand die geen muis of trackpad kan gebruiken. Dit is een handmatige test waarbij ik het toetsenbord gebruik om te zien of ik door de website kan navigeren.

<img width="500" alt="Screenshot 2024-04-16 at 14 09 16" src="https://github.com/Ryank2004/-Sprint-9-break-the-web/assets/25478764/0d518f88-a22b-4276-a564-5113d49e524c">


Het valt me gelijk op dat eer geen focus state is voor de navigatiebar. Linksonder in mijn scherm zie ik wel dat ik gefocust ben op een item alleen krijg ik geen visuele feedback. Ik ben dus een paar keer aan het tabben terwijl er dan "niets" gebeurt. Na door de navigatiebar te zijn getabt scrolt de website naar beneden en heeft weer geen duidelijke focus state. De website is dus niet toegankelijk voor mensen met een handicap of met andere redenen dat ze hun muis/trackpad niet kunne gebruiken.
Dit is erg slecht van hun aangezien een groot deel van hun klanten bejaard is. Het percentage van mensen die geen muis/trackpad kan gebruiken is dan groter dan normaal.

Het is erg belangrijk dat ze dit oplossen.
Dit kan je doen door een duidelijke focus state te maken.