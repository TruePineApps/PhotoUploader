# Privacybeleid voor Photo Uploader

**Ingangsdatum:** 5 januari 2027

---

### 1. Inleiding en identiteit

Dit privacybeleid beschrijft hoe **Marcel van Heerwaarden**, handelend onder de naam **True Pine Apps** ("de Ontwikkelaar"), omgaat met persoonsgegevens binnen de applicatie **Photo Uploader** ("de App"). De App is een persoonlijk hulpmiddel om foto's te uploaden naar Google Foto's en ze te organiseren in albums op basis van de lokale mappenstructuur.

Als ontwikkelaar gevestigd in Nederland zet ik mij in voor de bescherming van uw privacy, in overeenstemming met de Algemene Verordening Gegevensbescherming (AVG). De Ontwikkelaar is de verwerkingsverantwoordelijke voor de persoonsgegevens die in dit beleid worden beschreven.

**Contact:**  
**Marcel van Heerwaarden**, handelend onder de naam **True Pine Apps**  
KvK: 98723316  
E-mail: photouploader@truepineapps.com  
Project: https://github.com/truepineapps/photouploader  
Volledige contactgegevens: https://truepineapps.com/nl/imprint

---

*Disclaimer: Deze applicatie is niet officieel verbonden met of goedgekeurd door Google LLC. Google Photos is een handelsmerk van Google LLC.*

---

### 2. Welke persoonsgegevens worden verzameld en waarom

#### Gegevens die de Ontwikkelaar ontvangt

De Ontwikkelaar ontvangt uw **Google-e-mailadres** (en legt de datum vast waarop dit is geregistreerd), technische informatie zoals uw IP-adres, en alles wat u verzendt wanneer u contact opneemt met de Ontwikkelaar.

#### Google-account e-mailadres

Uw e-mailadres wordt verzameld voor de volgende doeleinden:

- Om u toe te voegen aan de geautoriseerde testerslijst in Google Cloud Console, wat vereist is om u te kunnen authenticeren en de App te gebruiken.
- Om contact met u op te nemen over de status van uw toegang (bijvoorbeeld als uw toegang wordt ingetrokken of bij meldingen over wijzigingen in het gegevensgebruik).

**Rechtsgrondslag:** De verwerking van uw e-mailadres is noodzakelijk om u toegang te verlenen tot de App en de testdienst te beheren. De rechtsgrondslag is [artikel 6, lid 1, onder b, AVG](https://gdpr-info.eu/art-6-gdpr/) — verwerking die noodzakelijk is voor de uitvoering van een dienst op uw verzoek.

Wanneer de verwerking niet strikt noodzakelijk is voor de uitvoering van de dienst — zoals het verzenden van meldingen over wijzigingen in uw toegang — is de rechtsgrondslag het gerechtvaardigd belang van de Ontwikkelaar bij het beheer van de toegang tot de App en het waarborgen van de goede werking daarvan ([artikel 6, lid 1, onder f, AVG](https://gdpr-info.eu/art-6-gdpr/)).

#### Technische informatie

Technische informatie, zoals IP-adressen, wordt verwerkt:

- Wanneer de app verbinding maakt met een True Pine Apps-server om te controleren op updates van dit privacybeleid.
- Door Google wanneer u inlogt en foto's uploadt naar Google Foto's.

**Rechtsgrondslag:** De Ontwikkelaar verwerkt technische informatie die via zijn updateservice wordt ontvangen op basis van zijn gerechtvaardigd belang bij het leveren en beveiligen van die dienst ([artikel 6, lid 1, onder f, AVG](https://gdpr-info.eu/art-6-gdpr/)).

#### Ondersteuningsberichten

Als u contact opneemt met de Ontwikkelaar, worden uw contactgegevens en bericht gebruikt om u te antwoorden. De rechtsgrondslag is het gerechtvaardigd belang van de Ontwikkelaar bij het bieden van ondersteuning ([artikel 6, lid 1, onder f, AVG](https://gdpr-info.eu/art-6-gdpr/)).

#### Gegevens verwerkt op uw apparaat

De App leest uw Google-naam, profielfoto en e-mailadres om weer te geven welk account actief is. De app slaat inlogtokens en uw instellingen op uw apparaat op. De Ontwikkelaar heeft hier geen toegang toe.

De Ontwikkelaar verzamelt **geen** wachtwoorden, betalingsgegevens of uw locatie. Locatie-informatie ingesloten in uw foto's gaat alleen naar Google Foto's (zie Sectie 3).

---

### 3. Fotoverwerking

Wanneer u de App gebruikt, worden uw foto's lokaal op uw apparaat verwerkt. De App leest uw fotobestanden uit uw lokale opslag, verwerkt ze in het geheugen en uploadt ze rechtstreeks naar uw eigen Google Photos-account via de Google Photos API. Dit omvat de overdracht van alle ingesloten metadata, zoals EXIF-data en locatie-informatie, naar Google Photos. Op geen enkel moment worden uw foto's opgeslagen op of doorgestuurd naar servers die onder beheer van de Ontwikkelaar staan.

U kunt uw foto's rechtstreeks beheren, bekijken en verwijderen via Google Photos, conform het beleid van Google. De Ontwikkelaar heeft nooit toegang tot de inhoud van uw foto's.

---

### 4. Google API-scopes en gebruik

De App vraagt toegang tot uw Google-account om de acties uit te voeren die nodig zijn voor de kernfunctionaliteit. De volgende toegangsscopes worden gebruikt:

- **`photoslibrary.appendonly`** — Om foto's te uploaden en albums aan te maken in uw Google Photos-bibliotheek.
- **`photoslibrary.readonly.appcreateddata`** — Om albums en foto's bij te houden die door de App zijn aangemaakt, zodat dubbele uploads worden voorkomen.
- **`photoslibrary.edit.appcreateddata`** — Om albumomslagen in te stellen en albums te organiseren die door de App zijn aangemaakt.
- **`userinfo.profile`** — Om uw naam en profielfoto in de App-interface weer te geven, zodat u kunt bevestigen welk account actief is.
- **`userinfo.email`** — Om uw account te identificeren, uw autorisatie tijdens de testfase te verifiëren en onderscheid te maken tussen gebruikers met identieke weergavenamen.

Het gebruik en de overdracht van informatie ontvangen van Google API's door de App is in overeenstemming met het [Gebruiksbeleid voor Google API-services](https://developers.google.com/terms/api-services-user-data-policy), inclusief de vereisten voor beperkt gebruik.

---

### 5. Google-diensten en verwerking

De App maakt gebruik van Google-diensten voor authenticatie en fotobeheer:

- **Google OAuth** — Google verifieert gebruikers en beheert het autorisatieproces. De App ontvangt of bewaart uw Google-accountwachtwoord niet.

- **Google Photos API** — De App verzendt geautoriseerde verzoeken naar Google om foto's te uploaden en albums te beheren in uw Google Photos-account.

- **Google Cloud Platform** — De App is geregistreerd op Google Cloud Platform, dat de API-configuratie en OAuth-inloggegevens van de applicatie beheert.

Google verwerkt informatie via haar diensten in overeenstemming met haar eigen voorwaarden en privacybeleid. Dit kan authenticatiemetadata en technische of beveiligingslogboeken omvatten.

De Ontwikkelaar heeft er bewust voor gekozen om geen logboekregistratie voor toegang in te schakelen in Google Cloud Platform. Dit betekent dat er geen overzicht wordt bijgehouden van wanneer u inlogt, welke foto's u uploadt of hoe vaak u de App gebruikt. In combinatie met Sectie 3 betekent dit dat de Ontwikkelaar noch uw foto's noch enige registratie van uw activiteit binnen de App bezit.

De Ontwikkelaar heeft geen toegang tot de interne servicelogboeken van Google en kan de inhoud of bewaartermijnen daarvan niet bepalen. De Ontwikkelaar heeft geen controle over de interne gegevensverwerkingsactiviteiten van Google.

Raadpleeg het [Privacybeleid van Google](https://policies.google.com/privacy) voor meer informatie over de verwerking van persoonsgegevens door Google.

---

### 6. Gegevensoverdracht buiten de Europese Unie

Google-diensten voor gebruikers in de Europese Economische Ruimte (EER) worden over het algemeen geleverd door Google Ireland Limited. Google LLC is gevestigd in de Verenigde Staten. Door de App te gebruiken, worden uw persoonsgegevens (e-mailadres, authenticatiemetadata en foto-inhoud) door Google verwerkt op servers die zich mogelijk buiten de EER bevinden.

Google heeft passende waarborgen geïmplementeerd voor internationale gegevensoverdracht in overeenstemming met de vereisten van de AVG, waaronder deelname aan het EU-US Data Privacy Framework. Zie voor meer informatie het [Privacybeleid van Google](https://policies.google.com/privacy) en het [Gegevensoverdrachtsraamwerk van Google](https://business.safety.google/gdpr/).

Onze hostingprovider, Junda B.V., maakt eveneens gebruik van subverwerkers. Sommige hiervan zijn Amerikaanse bedrijven of verwerken gegevens buiten de EER, bijvoorbeeld voor beveiliging, back-ups en uitgaande e-mail (Noord-Amerika). De waarborgen zijn het EU-US Data Privacy Framework, het adequaatheidsbesluit van de Europese Commissie voor Canada en/of Modelcontractbepalingen (Standard Contractual Clauses). Neem contact met ons op als u meer informatie of een kopie van de waarborgen wenst.

---

### 7. Contact met de True Pine Apps-website

De App neemt bij het opstarten contact op met `photouploader.truepineapps.com` om te controleren of de privacybeleid of de gebruiksvoorwaarden zijn bijgewerkt en downloadt de nieuwe versies als die beschikbaar zijn.
Als de controle niet kan worden voltooid vanwege een netwerkprobleem, gaat de App normaal verder en probeert zij de controle bij een latere opstart opnieuw uit te voeren.

Het verzoek bevat geen persoonlijke informatie over uw Google-account of de foto's die u uploadt. Echter, zoals bij elk internetverzoek, worden uw IP-adres en technische verbindingsinformatie verzonden naar onze server.

Wij gebruiken uw IP-adres niet om u te volgen. Onze website wordt gehost door Junda B.V., die technische verbindingsinformatie (zoals IP-adressen) vastlegt in serverlogboeken om de website veilig te laten functioneren. Zij verwerken deze gegevens namens ons onder strikte gegevensbeschermingsregels.

Technische informatie kan in serverlogboeken worden bewaard voor operationele en beveiligingsdoeleinden. De van toepassing zijnde bewaartermijnen worden beschreven in Sectie 8.

---

### 8. Bewaartermijnen

- **E-mailadres (actieve whitelist):** Bewaard voor de duur van uw actieve testtoegang.
- **E-mailadres (na verwijdering van de whitelist):** Verwijderd binnen **6 maanden** na verwijdering.
- **OAuth-tokens:** Alleen lokaal opgeslagen op uw apparaat; de Ontwikkelaar heeft geen toegang.
- **Website-serverlogboeken (inclusief IP-adressen):** Maandelijks gearchiveerd en verwijderd aan het einde van de daaropvolgende maand, dus maximaal ongeveer twee maanden bewaard. Kopieën in de back-ups van de hostingprovider kunnen gedurende een beperkte aanvullende periode behouden blijven totdat ze worden overschreven.
- **Berichten bij ondersteuning:** Verwijderd binnen **12 maanden** nadat uw vraag is opgelost.
- **Instellingen op uw apparaat:** Bewaard totdat u deze verwijdert. Het verwijderen van de App verwijdert deze mogelijk niet; neem contact met ons op als u hulp nodig heeft.

Opmerking over het bewaren van uw e-mailadres: Wij bewaren uw e-mailadres alleen zolang als nodig is om uw toegang te beheren of eventuele problemen bij de testtoegang op te lossen.

---

### 9. Speciale bepalingen voor de testfase

Omdat de App momenteel de status "Testen" heeft in de Google Cloud Console, gelden de volgende voorwaarden:

- **Gebruikerslimiet:** Google beperkt de testfase tot maximaal 100 testgebruikers.
- **Beheer van gebruikerslijst:** De lijst van geautoriseerde gebruikers wordt handmatig beheerd. Wanneer alle plaatsen bezet zijn, kunnen er geen nieuwe gebruikers worden toegevoegd. De toegang kan worden ingetrokken, bijvoorbeeld wanneer de test eindigt.
- **Opnieuw inloggen:** Tijdens het testen beëindigt Google uw autorisatie na 7 dagen, dus u moet opnieuw inloggen.
- **Melding:** Als uw toegang wordt ingetrokken, ontvangt u een korte melding op uw Google-e-mailadres.
- **Opnieuw aanvragen:** Als uw toegang is ingetrokken, kunt u contact opnemen met de Ontwikkelaar om opnieuw om toegang te vragen.

---

### 10. Gegevensbeveiliging

- **Lokale verwerking:** Foto's worden lokaal op uw apparaat verwerkt en rechtstreeks geüpload naar Google Foto's. Ze worden nooit opgeslagen op servers beheerd door True Pine Apps. Omdat de Ontwikkelaar geen toegang heeft tot uw fotobestand, worden er geen gegevens gebruikt voor reclame, profilering of voor het trainen van modellen voor kunstmatige intelligentie (AI). Houd er rekening mee dat zodra uw foto's bij Google zijn opgeslagen, het gebruik daarvan wordt beheerst door het [Privacybeleid van Google](https://policies.google.com/privacy).
- **Netwerkcommunicatie:** Communicatie met Google-diensten en de True Pine Apps-updateserver vindt plaats via HTTPS.
- **Authenticatie:** De App maakt gebruik van het OAuth 2.0-autorisatiemechanisme van Google. Uw Google-accountwachtwoord wordt rechtstreeks ingevoerd op de authenticatiepagina's van Google en is nooit toegankelijk voor de Ontwikkelaar.
- **Opslag van authenticatietokens:** OAuth-vernieuwingstokens worden lokaal op uw apparaat opgeslagen. Deze worden niet doorgestuurd naar servers beheerd door True Pine Apps.
- **Minimalisatie van data gebruik:** De App vraagt alleen de Google API-machtigingen aan die noodzakelijk zijn voor de vermelde functionaliteit. De Ontwikkelaar gebruikt uw foto's of Google-accountgegevens niet voor reclame, profilering of AI-training.
- **Geautomatiseerde besluitvorming:** De App maakt geen gebruik van geautomatiseerde besluitvorming of profilering zoals gedefinieerd onder [artikel 22 AVG](https://autoriteitpersoonsgegevens.nl/algemene-verordening-gegevensbescherming-avg#hoofdstuk-iii-rechten-van-de-betrokkene-artikel-22).

---

### 11. Gegevensbeschermingseffectbeoordeling

De Ontwikkelaar heeft beoordeeld of een Gegevensbeschermingseffectbeoordeling (DPIA) vereist is op grond van [artikel 35 AVG](https://autoriteitpersoonsgegevens.nl/algemene-verordening-gegevensbescherming-avg#hoofdstuk-iv-verwerkingsverantwoordelijke-en-verwerker-artikel-35).

Gezien het feit dat:

- De App foto's lokaal verwerkt en rechtstreeks doorstuurt naar het Google Photos-account van de gebruiker.
- De Ontwikkelaar geen foto-inhoud ontvangt of daartoe toegang heeft.
- De Ontwikkelaar Google-account e-mailadressen verzamelt en bewaart voor het beheer van de testtoegang.
- De updatecontrole van de App verbinding maakt met de True Pine Apps-server, waar technische informatie kan worden verwerkt door de hostingprovider.

Wordt de verwerking niet geacht een hoog risico op te leveren voor uw rechten en vrijheden. Er is daarom geen formele DPIA uitgevoerd. Deze beoordeling wordt herzien indien de functionaliteit van de App materieel wijzigt.

---

### 12. Uw rechten onder de AVG

Op grond van de AVG heeft u de volgende rechten met betrekking tot uw persoonsgegevens. Om een van deze rechten uit te oefenen, kunt u contact opnemen met de Ontwikkelaar via **photouploader@truepineapps.com**.

- **Recht op inzage ([Artikel 15](https://gdpr-info.eu/art-15-gdpr/)):** U kunt een kopie opvragen van de persoonsgegevens die over u worden bewaard. Dit omvat uw Google-account e-mailadres, de datum waarop het is geregistreerd, eventuele berichten bij ondersteuning en technische gegevens over u die kunnen worden geïdentificeerd. U kunt ook de aanvullende informatie opvragen over de verwerking zoals vereist op grond van Artikel 15 AVG.
- **Recht op rectificatie ([Artikel 16](https://gdpr-info.eu/art-16-gdpr/)):** U kunt verzoeken om correctie van onjuiste persoonsgegevens die door de Ontwikkelaar worden bewaard, zoals een onjuist Google-account e-mailadres.
- **Recht op gegevenswissing ([Artikel 17](https://gdpr-info.eu/art-17-gdpr/)):** U kunt verzoeken om uw e-mailadres te verwijderen van de testerslijst. Merk op dat verwijdering tevens betekent dat u de App niet langer kunt gebruiken, aangezien uw e-mailadres vereist is voor authenticatie.
- **Recht op beperking van de verwerking ([Artikel 18](https://gdpr-info.eu/art-18-gdpr/)):** In bepaalde gevallen kunt u verzoeken dat de Ontwikkelaar uw gegevens bewaart, maar stopt met het gebruik daarvan. Als dit van toepassing is op uw e-mailadres, kan uw testtoegang tijdens de beperking worden opgeschort.
- **Recht van bezwaar ([Artikel 21](https://gdpr-info.eu/art-21-gdpr/)):** U kunt om redenen die verband houden met uw specifieke situatie bezwaar maken tegen verwerking op basis van een gerechtvaardigd belang.
- **Recht op overdraagbaarheid van gegevens ([Artikel 20](https://gdpr-info.eu/art-20-gdpr/)):** U kunt verzoeken om de gegevens die u heeft verstrekt voor het gebruik van de App, zoals uw e-mailadres, in een veelgebruikt digitaal formaat.
- **Recht om Google-toegang in te trekken:** U kunt de toegang van de App tot uw Google-account op elk moment intrekken via uw [Google-beveiligingsinstellingen](https://myaccount.google.com/permissions).
- **Recht om een klacht in te dienen:** U heeft het recht om een klacht in te dienen bij de Autoriteit Persoonsgegevens via [autoriteitpersoonsgegevens.nl](https://www.autoriteitpersoonsgegevens.nl).

De Ontwikkelaar reageert op elk verzoek met betrekking tot rechten binnen **één maand** na ontvangst, zoals vereist door [artikel 12, lid 3, AVG](https://gdpr-info.eu/art-12-gdpr/).

---

### 13. Wijzigingen in dit beleid

Als dit privacybeleid op een wezenlijke manier wordt gewijzigd, stelt de Ontwikkelaar actieve testers in de App en per e-mail op de hoogte ten minste **14 dagen voordat** de wijzigingen van kracht worden. Om in-app meldingen mogelijk te maken, voert de App bij het opstarten de in Sectie 7 beschreven updatecontrole uit.

Het bijgewerkte beleid wordt ook gepubliceerd op [photouploader.truepineapps.com](https://photouploader.truepineapps.com) met een herziene ingangsdatum.

Waar vereist door de toepasselijke wetgeving, verkrijgt de Ontwikkelaar eventuele noodzakelijke aanvullende toestemming voordat wijzigingen in de verwerking van persoonsgegevens worden doorgevoerd.

---

### 14. Contactgegevens

Voor vragen over dit beleid of om uw rechten uit te oefenen, kunt u contact opnemen met:

**Marcel van Heerwaarden**, handelend onder de naam **True Pine Apps**  
KvK: 98723316  
E-mail: photouploader@truepineapps.com  
Project: https://github.com/truepineapps/photouploader  
Volledige contactgegevens: https://truepineapps.com/nl/imprint
