## 15:e Mars
### Vad har jag gjort?
Jag har kommit på min idé - att jag ska göra en hemsidan som hjälper användaren bygga en dator. Jag har beskrivit funktionaliteten på sidan genom att bland annat förklara hur databasen och användarinformationen hänger ihop. Jag har även gjort skisser på hur alla mina sidor ska se ut.
### Vad var svårt? / Vad hade jag problem med?
Inget var direkt svårt eftersom jag visste vad jag ville göra sen tidigare. Det ända jag var tvungen att komma på var hur min sida skulle se ut, men det gick ganska lätt. 
### Vad ska jag göra nästa gång?
Nästa gång ska jag göra mitt ER-diagram vilket jag tror kommer ta ganska lång tid då jag inte riktigt vet än hur databasstrukturen kommer att se ut. 

## 22:e Mars

### Vad har jag gjort?
Idag har jag gjort färdigt det sista i min projektplan, dvs gjort färdigt fil- och databasstrukturen med ER-diagram. Dessutom har jag börjat på min databas och lagt in de tabeller och attribut som finns i mitt ER-diagram. Jag har även startat vagrant och börjat arbeta på navigationen.

### Vad var svårt? / Vad hade jag problem med?
Det var svårt att göra många till många relation i ER-diagrammet, men efter jag frågade David visste jag hur jag skulle göra.

### Vad ska jag göra nästa gång?
Göra klart navigationen och börja med inloggningen. Tror det kommer bli relativt enkelt då jag har gjort det många gånger förut.

## 29:e Mars

### Vad har jag gjort?
Idag har jag gjort färdigt navigationen för mina sidor samt börjat med registrering- och loginsystemet.  

### Vad var svårt? / Vad hade jag problem med?
Det var svårt att göra formuläret på sättet jag ville ha det. Först tänkte jag att jag skulle ha allting i registrerings-formuläret, alltså både inloggningsuppgifter och information om datorn. Men detta blev för rörigt och därför tänker jag dela upp det i två steg, alltså ett steg för inloggningsinformationen och en annan för datorinformationen

### Vad ska jag göra nästa gång?
Göra klart registrering- och login-systemet.

## 12:e April

### Vad har jag gjort?
Gjort klart registrering- och inloggningssystemet, lagt till ett system för felmeddelanden, samt gjort lite css. 

### Vad var svårt? / Vad hade jag problem med?
Själva kodandet var inte så svårt. Det som var svårt var mer hur jag skulle använda koden för att få sidan att fungera användarvänligt. Exempelvis visste jag inte om jag ville redirecta till hemsidan efter man loggat in (och att man var utloggad), eller om jag skulle redirecta direkt till "my computer" (som inloggad) där man sedan skriver in budget och liknande. Jag bestämde mig för att göra det senare.

### Vad ska jag göra nästa gång?
Nästa gång ska jag göra klart en "post" för formuläret till datorinformationen. Alltså föra in information från formuläret för datorinformationen i databasen. 

## 19:e April

### Vad har jag gjort?
Gjort klart formuläret för datorinformationen så att informationen skickas in och lagras i databasen. Informationen är kopplad till användaren med hjälp av user_id som finns i samma tabell som informationen.

### Vad var svårt? / Vad hade jag problem med?
I början av lektionen märkte jag att min kod började bli väldigt rörig med många olika variabelnamn och routes som liknade varandra. Detta gjorde det svårt för mig att hitta bland koden. Löste det genom att ta bort vissa som var onödiga, samt bytte vissa namn så det blev mer logiskt. Förutom detta gick själva kodandet ganska bra.

### Vad ska jag göra nästa gång?
Hämta all information om datordelarna på internet och lägga in det i databasen. Efter det ska jag skriva algoritmen som använder datorinformationen från användaren för att hämta korrekta komponenter från databasen för att på så sätt bygga en optimal dator åt användaren.  

## 26:e April

### Vad har jag gjort?
Jag har lagt in nästan alla komponenter som behövs i databasen.

### Vad var svårt? / Vad hade jag problem med?
Det tog mycket längre tid än vad jag trodde då jag var tvungen att söka upp komponenterna och kolla så att varje del är kompatibel med de andra. Detta tog extremt mycket tid vilket gjorde att jag inte hann lika långt som jag hade trodde.

### Vad ska jag göra nästa gång?
För att hinna klart i tid måste jag troligen jobba en hel del hemma. Då ska jag lägga in resterande komponenter i databasen samt skriva algoritmen som tar fram datorn. Efter detta är jag klar med själva funktionaliteten på min sida. Det som kvarstår är dock att finslipa css samt se vilka saker jag har missat i kunskapskraven.

## 28:e April

### Vad har jag gjort?
Lagt in resterande komponenter i databasen, samt börjat med att hämta informationen från databasen som jag behöver för att skriva algoritmen.

### Vad var svårt? / Vad hade jag problem med?
Jag stötte på ganska mycket problem eftersom jag hade skrivit all kod i POST då det egentligen skulle ligga i GET. Detta berodde på att jag inte riktigt hade förstått skillnaderna mellan GET och POST samt hur de fungerade med varandra. Efter jag fick hjälp av en klasskompis lyckades jag dock lösa problemet samt förstå mer hur det funkar med GET och POST.  

### Vad ska jag göra nästa gång?
Nästa gång ska jag börja skriva själva koden som skickar datorkomponenterna till en SLIM-fil där jag ska loopa igenom dessa för att skapa ett gränssnitt för det. 

## 29:e April

### Vad har jag gjort?
Har gjort så att korrekta komponenter hämtas från databasen utifrån användarens önskemål. Dessa skickas sedan med till en SLIM-fil där jag loopar igenom dessa komponenter för att skapa boxar för varje komponent. 

### Vad var svårt? / Vad hade jag problem med?
Det som var svårt var när jag skulle skriva felhantering för om användarens budget var lägre än den billigaste datorn. Då fick jag problem när jag skulle skicka med en sträng till SLIM-filen. Jag vet inte riktigt hur jag ska lösa problemet på ett snyggt sätt men har gjort en tillfällig lösning som jag hoppas kunna ändra till något bättre med lärarens hjälp på torsdag.

### Vad ska jag göra nästa gång?
Göra klart så att alla komponenter visas för alla olika önskemål, felhantera och finslipa. 
 
