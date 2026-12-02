---
site: sandpaper::sandpaper_site
---
De module *Introductie geodata* is ontwikkeld voor erfgoedvrijwilligers en
professionals die met erfgoedgegevens werken. In de eerdere modules,
[*Dataorganisatie in spreadsheets voor bouwhistorie*](https://digitaal-erfgoed-trainingen.github.io/Dataorganisatie_spreadsheets_bouwhistorie/)
en
[*Datakwaliteitsrichtlijnen RCE*](https://digitaal-erfgoed-trainingen.github.io/datakwaliteitrichtlijnen_RCE/),
heb je geleerd hoe je tabulaire data goed organiseert en waar ruimtelijke data
aan moet voldoen. In deze module zie je wat geodata precies is en wat je ermee
kunt doen.

## Geodata

Bijna alle erfgoed heeft een plek. Neem het historisch glas uit de eerdere
modules: een glas-in-loodraam in een monumentale kerk zit altijd in een
gebouw, en dat gebouw staat ergens. Hetzelfde geldt voor een monument of een
archeologische vondst. Door die plek vast te
leggen als geodata kun je erfgoedgegevens op een kaart tonen, combineren met
andere bronnen en analyseren op basis van ligging. Welke gebouwen met
historisch glas zijn een rijksmonument? Welke liggen binnen een beschermd
stadsgezicht? Dat soort vragen kun je alleen beantwoorden met geodata.

## Afbeeldingen: welke locatie bedoel je?

Bij het documenteren van glas worden vaak foto's gemaakt. In de module
[*Dataorganisatie in spreadsheets voor bouwhistorie*](https://digitaal-erfgoed-trainingen.github.io/Dataorganisatie_spreadsheets_bouwhistorie/)
heb je gezien dat het belangrijk is om een duidelijk onderscheid te maken
tussen eigenschappen van de afbeelding en eigenschappen van het afgebeelde
object. Bij de locatie is dat lastig, want een
foto heeft er vaak twee:

- de **locatie van het object**: het gebouw waarin het raam zit;
- de **locatie van de fotograaf**: het standpunt van waaruit de foto is
  gemaakt. Veel camera's en telefoons slaan die automatisch op in de
  bestandsgegevens.

Een foto van een kerkraam die vanaf de overkant van de straat is genomen, heeft
dus eigenlijk twee verschillende coördinaten. Leg je maar een locatie vast, vermeld dan altijd
welke van de twee je bedoelt.

Bij een museumobject, zoals een schilderij, kan het nog ingewikkelder worden.
Zo'n werk is op een bepaalde plek gemaakt, heeft in de loop der tijd op
verschillende plekken gehangen en bevindt zich nu in een museum of depot. Hetzelfde geldt voor archeologische
vondsten, zoals die op
[Portable Antiquities of the Netherlands (PAN)](https://portable-antiquities.nl/pan/#/public):
een munt of mantelspeld is ergens gemaakt, ergens verloren en eeuwen later
gevonden, en ligt nu bij de vinder of in een museum. Voor onderzoek is vooral
de vindplaats waardevol. Eén object kan dus meerdere locaties hebben, elk met
een eigen betekenis en vaak ook een eigen periode. Leg daarom niet alleen vast *waar*, maar ook *wat* die locatie betekent en
*wanneer* die gold.

De module bestaat uit drie lessen:

1. **Introductie**: wat is geodata, wat is het verschil tussen vector- en
   rasterdata, en wat is een coördinaatreferentiestelsel (CRS)?
2. **Rasterdata**: wat is rasterdata, waar wordt het voor gebruikt, en waarom
   is een kaart als geodata meer dan een plaatje?
3. **Vectordata**: vectordata als tabel met een geometriekolom, het CRS, en
   ruimtelijke bewerkingen zoals spatial joins en buffers.

## Doelgroep

De module is bedoeld voor iedereen die met erfgoeddata werkt en wil begrijpen
wat geodata is en wat je ermee kunt. Er wordt in deze module niet met
rasterdata gewerkt; de nadruk ligt op vectordata.

## Leerdoelen

Na afloop van deze module kan de deelnemer:

* uitleggen wat geodata is en hoe het verschilt van andere data;
* het onderscheid maken tussen vectordata en rasterdata, en voorbeelden van
  beide noemen;
* uitleggen waarom een coördinaatreferentiestelsel (CRS) nodig is en hoe het
  met een EPSG-code wordt aangeduid;
* uitleggen dat vectordata bestaat uit een tabel met attributen, een
  geometriekolom en metadata over het CRS;
* uitleggen wat een spatial join en een buffer zijn en herkennen wanneer je
  ze inzet.

:::::::::::::::::::::::::::::::::::::::::: prereq

**Voorkennis**

Voor deze module is geen specifieke voorkennis vereist. Het helpt wel als je de
eerdere modules hebt gevolgd, omdat deze module daarop voortbouwt:

* [*Dataorganisatie in spreadsheets voor bouwhistorie*](https://digitaal-erfgoed-trainingen.github.io/Dataorganisatie_spreadsheets_bouwhistorie/)
* [*Relationeel model en database-gebruik voor bouwhistorie data*](https://digitaal-erfgoed-trainingen.github.io/Relationele_database_bouwhistorie/)
* [*Datakwaliteitsrichtlijnen RCE*](https://digitaal-erfgoed-trainingen.github.io/datakwaliteitrichtlijnen_RCE/)

Volg om te beginnen de instructies [hieronder](learners/setup.md).

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::::: callout

## Voor docenten

Geef je deze module tijdens een workshop? Raadpleeg dan de [docentenhandleiding](instructors/instructor-notes.md).

::::::::::::::::::::::::::::::::::::::::::::::::::
