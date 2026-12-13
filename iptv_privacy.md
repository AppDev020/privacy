# IPTV Player Privacy Policy

_Last updated: 13 December 2026_

English · [Nederlands](#privacybeleid-iptv-player)

This policy explains what data the Android app IPTV Player (`com.appdev020.iptv`) uses and why.

**What the app does**

IPTV Player plays live TV, radio, films and series from an IPTV provider that you choose. The app contains no channels or films itself. You enter the details of your own provider account, or the link to a playlist (M3U).

**In short**

We have no servers for this app and no accounts with us. The app sends nothing to us. It has no analytics, no crash reporting and no ads. Everything the app stores stays on your device. The app connects to your IPTV provider and, only when you use these features, to SubDL, Cloudflare, your Chromecast and other devices on your local network (see "Where data goes").

If you have agreed to share usage and diagnostics data with Google, Google Play may show us anonymous crash and performance statistics for the app. That runs through Google Play, not through the app.

**Data stored on your device**

The app stores the following on your device only.

Provider details: the server address, username and password, or the playlist link and guide link that you enter. They are stored encrypted (AES-256, with a key in the Android Keystore). The same goes for your list of earlier playlist links, your SubDL key and your parental control PIN. The PIN is stored as a salted hash, never as the code itself.

Favourites and viewing: your favourites, hidden categories, the last channel you watched, your place in films and episodes, which episodes you have seen and your subtitle languages. They are stored in the private storage of the app.

Cache: the app keeps the channel list, the TV guide and the film and series lists on your device so it starts faster. The channel list of a playlist account is stored encrypted, because its links can contain your login details. Downloaded subtitles are kept in the cache as well.

Backup: the app is excluded from Android's automatic cloud backup and device transfer, so nothing is copied to Google Drive or to a new phone by itself. You can make a backup yourself under Other in the app. It holds your accounts, favourites, hidden categories, last channel, favourite films and series, viewing progress, your grid and settings in one file, encrypted with a password you choose (AES-256). You choose where the file is saved. The app sends it nowhere; if you save it in a cloud service, that service handles the file under its own terms. The parental PIN and the remote control codes are not included. On a new device you restore the file with the same password, or you enter your accounts again.

Logs: in the release version the app's own log messages are removed, so channel names and error details do not end up in the Android system log.

**Where data goes**

The app connects to the parties below. We receive nothing from any of them.

Your IPTV provider: the app connects to the address you entered. It sends your login details and asks for channel lists, the TV guide, films, series, streams and catch-up. The provider also sees your IP address and a standard app identifier (User-Agent). What your provider does with that falls under its own privacy policy. We have no influence on it.

Unencrypted connections: many IPTV providers only offer plain http, so the app allows it. With an http address, your login details and what you watch can be read by others on the network. Use an https address if your provider offers one.

Logos: channel logos are loaded from the addresses in your provider's list. Those can be servers other than your provider's. They see your IP address.

Subtitles (optional): only if you enter a SubDL key and search for subtitles, the app sends your key, the title of the film or series, the chosen languages and, for series, the season and episode number to api.subdl.com. The subtitle file comes from dl.subdl.com. SubDL sees your IP address and processes the request under its own privacy policy.

Speed test (optional): only when you start it, the app downloads a test file from speed.cloudflare.com and measures the lookup time, the delay and the download speed. It does not test against your provider. Cloudflare sees your IP address, see the [Cloudflare Privacy Policy](https://www.cloudflare.com/privacypolicy/). We do not receive the result.

Casting (optional): the app uses Google Cast, part of Google Play services, and Google's standard receiver. When you cast, the app gives the stream address to the Chromecast, which then fetches the stream itself. For many providers that address contains your username and password. Google Play services also looks for Chromecasts on your local network. Google processes that under the [Google Privacy Policy](https://policies.google.com/privacy).

Remote control (optional): the app can find and control other devices on your local network, such as another device with this app, a Kodi or a Chromecast. To do this it announces itself on the network (mDNS) and runs a small web server on your device, protected by a six-digit code. For a Kodi, the app sends commands, and the text you type or dictate, to the address you entered. This connection is not encrypted. The Kodi address, username and password are stored encrypted on your device. When you dictate text, the speech recognizer of your device processes the sound; the app only receives the text. Nothing goes to us.

**Permissions**

The app does not ask for access to your contacts, location, microphone or camera. It declares these permissions:

- Internet, to connect to your provider and the services above.
- Foreground service for media playback and notifications, to keep playing when the app is in the background and to show the playback notification.
- Notifications, to show that playback notification on Android versions that ask for permission first.
- Access to devices on your local network, to find and control devices with the remote control (see above).

**Parental control (optional)**

You can set a 4-digit PIN. The app then hides categories whose name suggests adult content, and the settings are locked behind the PIN. Recognition works on the category name, so a category with a different name is not recognised. The PIN stays on your device and we cannot reset it. If you forget it, clear the app data in the Android settings. Your accounts disappear with it.

**What the app does not do**

The app does not:

- create accounts with us or ask for your name or e-mail address
- show ads
- use analytics or tracking
- send crash reports to us
- use the Android advertising ID
- sell personal data

**Third parties**

Their own privacy terms apply to what they receive:

- Your IPTV provider, and the servers behind the logos in its list
- SubDL (subdl.com), for subtitles
- Cloudflare, for the speed test, see the [Cloudflare Privacy Policy](https://www.cloudflare.com/privacypolicy/)
- Google, for Google Cast and Google Play services, see the [Google Privacy Policy](https://policies.google.com/privacy)

**Retention and deleting**

Data stays on your device until you remove it. You can remove one account in the settings of the app; its favourites go with it. "Clear data" in the settings removes all accounts, favourites, the playlist history, the cached lists and the other app settings from the device. Uninstalling the app or clearing the app data in Android removes everything. Third parties keep what they receive under their own terms.

**Your rights**

If you live in the EU, you can ask for access to, correction of or deletion of data about you, or object to its use. We hold no data about you, because the app sends us nothing. There is nothing for us to give, correct or delete. You manage the data on your device yourself, as described above. For data at your provider or the other parties, contact them. You can also complain to the Dutch Data Protection Authority (Autoriteit Persoonsgegevens).

**Children**

The app is not directed at children under 13. The channels and films come from your own provider and can include content for adults. Parental control (see above) helps hide adult categories.

**Changes**

If this policy changes, we update the date at the top. The current version is on this page.

**Contact**

Privacy questions: appdev020@proton.me

---

# Privacybeleid IPTV Player

_Laatst bijgewerkt: 13 december 2026_

[English](#iptv-player-privacy-policy) · Nederlands

Dit beleid beschrijft welke gegevens de Android-app IPTV Player (`com.appdev020.iptv`) gebruikt en waarom.

**Wat de app doet**

IPTV Player speelt live tv, radio, films en series af van een IPTV-provider die u zelf kiest. De app bevat zelf geen zenders of films. U voert de gegevens van uw eigen provideraccount in, of de link naar een afspeellijst (M3U).

**Kort samengevat**

Wij hebben geen servers voor deze app en geen accounts bij ons. De app stuurt niets naar ons. Er zijn geen analyses, geen crashmeldingen en geen advertenties. Alles wat de app bewaart, blijft op uw toestel. De app maakt verbinding met uw IPTV-provider en, alleen als u deze functies gebruikt, met SubDL, Cloudflare, uw Chromecast en andere toestellen op uw lokale netwerk (zie "Waar gegevens heen gaan").

Hebt u ingestemd met het delen van gebruiks- en diagnostische gegevens met Google, dan kan Google Play ons anonieme crash- en prestatiecijfers van de app tonen. Dat loopt via Google Play, niet via de app.

**Gegevens op uw toestel**

De app bewaart het volgende alleen op uw toestel.

Providergegevens: het serveradres, de gebruikersnaam en het wachtwoord, of de afspeellijstlink en tv-gidslink die u invoert. Ze worden versleuteld bewaard (AES-256, met een sleutel in de Android Keystore). Hetzelfde geldt voor uw lijst met eerdere afspeellijstlinks, uw SubDL-sleutel en de pincode van het ouderlijk toezicht. De pincode wordt bewaard als hash met zout, nooit als de code zelf.

Favorieten en kijkgedrag: uw favorieten, verborgen categorieën, de laatste zender die u keek, uw plek in films en afleveringen, welke afleveringen u zag en uw ondertiteltalen. Ze staan in de privéopslag van de app.

Cache: de app bewaart de zenderlijst, de tv-gids en de lijsten met films en series op uw toestel, zodat de app sneller start. De zenderlijst van een afspeellijstaccount wordt versleuteld bewaard, omdat de links daarin uw inloggegevens kunnen bevatten. Gedownloade ondertitels staan ook in de cache.

Back-up: de app is uitgesloten van de automatische cloudback-up en de toestelverhuizing van Android, dus er wordt niets uit zichzelf gekopieerd naar Google Drive of naar een nieuwe telefoon. U kunt zelf een back-up maken bij Overig in de app. Die bevat uw accounts, favorieten, verborgen categorieën, laatste zender, favoriete films en series, kijkvoortgang, uw raster en voorkeuren in één bestand, versleuteld met een wachtwoord dat u kiest (AES-256). U kiest zelf waar het bestand komt te staan. De app stuurt het nergens heen; bewaart u het bij een clouddienst, dan verwerkt die dienst het bestand volgens de eigen voorwaarden. De pincode van het ouderlijk toezicht en de codes van de afstandsbediening zitten er niet in. Op een nieuw toestel zet u het bestand terug met hetzelfde wachtwoord, of voert u uw accounts opnieuw in.

Logboeken: in de releaseversie worden de eigen logmeldingen van de app verwijderd, zodat zendernamen en foutdetails niet in het Android-systeemlog terechtkomen.

**Waar gegevens heen gaan**

De app maakt verbinding met de onderstaande partijen. Wij ontvangen niets van hen.

Uw IPTV-provider: de app maakt verbinding met het adres dat u invoerde. Ze stuurt uw inloggegevens mee en vraagt zenderlijsten, de tv-gids, films, series, streams en terugkijken op. De provider ziet ook uw IP-adres en een standaard appkenmerk (User-Agent). Wat uw provider daarmee doet, valt onder het eigen privacybeleid van de provider. Wij hebben daar geen invloed op.

Onversleutelde verbindingen: veel IPTV-providers bieden alleen gewoon http, dus de app staat dat toe. Bij een http-adres kunnen anderen op het netwerk uw inloggegevens en wat u kijkt meelezen. Gebruik een https-adres als uw provider dat aanbiedt.

Logo's: zenderlogo's worden geladen van de adressen in de lijst van uw provider. Dat kunnen andere servers zijn dan die van uw provider. Zij zien uw IP-adres.

Ondertitels (optioneel): alleen als u een SubDL-sleutel invoert en naar ondertitels zoekt, stuurt de app uw sleutel, de titel van de film of serie, de gekozen talen en bij series het seizoen- en afleveringsnummer naar api.subdl.com. Het ondertitelbestand komt van dl.subdl.com. SubDL ziet uw IP-adres en verwerkt de aanvraag volgens het eigen privacybeleid.

Snelheidstest (optioneel): alleen als u hem start, downloadt de app een testbestand van speed.cloudflare.com en meet de zoektijd, de vertraging en de downloadsnelheid. Er wordt niet tegen uw provider getest. Cloudflare ziet uw IP-adres, zie het [privacybeleid van Cloudflare](https://www.cloudflare.com/privacypolicy/). Wij ontvangen de uitkomst niet.

Casten (optioneel): de app gebruikt Google Cast, onderdeel van Google Play-services, en de standaardreceiver van Google. Als u cast, geeft de app het streamadres door aan de Chromecast, die de stream zelf ophaalt. Bij veel providers bevat dat adres uw gebruikersnaam en wachtwoord. Google Play-services zoekt ook naar Chromecasts op uw lokale netwerk. Google verwerkt dat volgens het [privacybeleid van Google](https://policies.google.com/privacy).

Afstandsbediening (optioneel): de app kan andere toestellen op uw lokale netwerk zoeken en bedienen, zoals een ander toestel met deze app, een Kodi of een Chromecast. Daarvoor maakt ze zichzelf bekend op het netwerk (mDNS) en draait ze een kleine webserver op uw toestel, beveiligd met een code van zes cijfers. Bij een Kodi stuurt de app opdrachten, en de tekst die u typt of inspreekt, naar het adres dat u invoerde. Die verbinding is niet versleuteld. Het Kodi-adres, de gebruikersnaam en het wachtwoord worden versleuteld op uw toestel bewaard. Als u tekst inspreekt, verwerkt de spraakherkenner van uw toestel het geluid; de app ontvangt alleen de tekst. Er gaat niets naar ons.

**Toestemmingen**

De app vraagt geen toegang tot uw contacten, locatie, microfoon of camera. Ze meldt deze rechten aan:

- Internet, om verbinding te maken met uw provider en de diensten hierboven.
- Voorgrondservice voor het afspelen van media en meldingen, om door te spelen als de app op de achtergrond staat en om de afspeelmelding te tonen.
- Meldingen, om die afspeelmelding te tonen op Android-versies die eerst om toestemming vragen.
- Toegang tot toestellen op uw lokale netwerk, om toestellen met de afstandsbediening te zoeken en te bedienen (zie hierboven).

**Ouderlijk toezicht (optioneel)**

U kunt een pincode van 4 cijfers instellen. De app verbergt dan categorieën waarvan de naam op inhoud voor volwassenen wijst, en de instellingen zitten op slot achter de pincode. De herkenning werkt op de categorienaam, dus een categorie met een andere naam wordt niet herkend. De pincode blijft op uw toestel en wij kunnen hem niet terugzetten. Bent u hem vergeten, wis dan de app-gegevens in de Android-instellingen. Uw accounts verdwijnen dan ook.

**Wat de app niet doet**

De app doet het volgende niet:

- accounts bij ons aanmaken of om uw naam of e-mailadres vragen
- advertenties tonen
- analyses of tracking gebruiken
- crashmeldingen naar ons sturen
- het Android-advertentie-ID gebruiken
- persoonsgegevens verkopen

**Derden**

Voor wat zij ontvangen gelden hun eigen privacyvoorwaarden:

- Uw IPTV-provider, en de servers achter de logo's in de lijst van uw provider
- SubDL (subdl.com), voor ondertitels
- Cloudflare, voor de snelheidstest, zie het [privacybeleid van Cloudflare](https://www.cloudflare.com/privacypolicy/)
- Google, voor Google Cast en Google Play-services, zie het [privacybeleid van Google](https://policies.google.com/privacy)

**Bewaartermijn en verwijderen**

Gegevens blijven op uw toestel staan tot u ze verwijdert. Een account verwijdert u in de instellingen van de app; de favorieten gaan mee. "Gegevens wissen" in de instellingen haalt alle accounts, favorieten, de afspeellijstgeschiedenis, de gecachete lijsten en de overige app-instellingen van het toestel. De app verwijderen of de app-gegevens wissen in Android haalt alles weg. Derden bewaren wat zij ontvangen volgens hun eigen voorwaarden.

**Uw rechten**

Woont u in de EU, dan kunt u vragen om inzage in, correctie of verwijdering van gegevens over u, of bezwaar maken tegen het gebruik ervan. Wij hebben geen gegevens over u, omdat de app ons niets stuurt. Er is dus niets dat wij kunnen geven, corrigeren of verwijderen. De gegevens op uw toestel beheert u zelf, zoals hierboven staat. Voor gegevens bij uw provider of de andere partijen neemt u contact met hen op. U kunt ook een klacht indienen bij de Autoriteit Persoonsgegevens.

**Kinderen**

De app is niet bedoeld voor kinderen onder 13 jaar. De zenders en films komen van uw eigen provider en kunnen inhoud voor volwassenen bevatten. Ouderlijk toezicht (zie hierboven) helpt om categorieën voor volwassenen te verbergen.

**Wijzigingen**

Verandert dit beleid, dan passen we de datum bovenaan aan. De huidige versie staat op deze pagina.

**Contact**

Privacyvragen: appdev020@proton.me
