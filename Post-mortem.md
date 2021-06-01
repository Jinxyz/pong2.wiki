# Titel

Rasmus Gillberg. 2021-06-01

## Inledning

Målet var att skapa ett program som använde sig av antingen en databas eller ett nätverk. Detta arbete var tänkt att skapa ett Pong-spel som gick att spela över nätverk. Arbetet har arbetats på genom att först planera, sedan arbeta och försöka lösa de problem som uppstår medan jag arbetat. 

## Bakgrund

Arbetet hade inte så många delar; planering, genomförande, planera om och sedan genomföra planeringen.

Min idé var att skapa ett Pong som skulle spelas mot varandra över nätverk. Arbetet planerades först med ett klassdiagram, men jag insåg att jag inte visste vilka klasser jag behövde så jag försökte lista ut det först. Då skrev jag i min planering.md vad jag kunde behöva för olika klasser och vad de skulle utföra för uppgift. Detta var dock väldigt översiktligt eftersom jag aldrig riktigt förstått MVC och hur de olika delarna ska kommunicera med varandra. När mina anteckningar om vad klasserna skulle göra var klar tänkte jag göra klart klassdiagrammet, men jag tyckte inte att det var nödvändigt när jag redan hade mina anteckningar. I planering.md skrev jag översiktliga tankar om vad jag skulle arbeta med, men det är borta eftersom det bara var temporära anteckningar. 

När jag väl arbetade och började genomföra programmet så började jag med att arbeta med nätverksdelen. Det främsta var att skapa någonting som kunde köras över nätverk, då tänkte jag att det var bäst att börja med att göra så att man kan ansluta till varandra. Efter det var planen att utveckla någonting som man kunde spela med/mot varandra. Planen var att man skulle ansluta till varandra från två olika enheter och att man kan spela mot varandra i realtid så att båda sidorna uppdateras samtidigt. Istället kan man göra ett program som skickar någonting och sedan väntar på respons. 

När jag arbetade på Pong så gick det inte så bra. Klienten och servern kunde ansluta men ingenting hände efter det, och det var här jag fastnade. Jag blev direkt osäker på hur programmet borde fungera och vad som skulle prioriteras. Jag tänkte göra spelet och sedan implementera nätverket i det, men det var svårt att tänka ut hur programmen skulle kommunicera med varandra och vad som skulle göra vad. Vilken klass skulle köras var och vad behöver jag? Jag fastnade här och då började jag planera om för jag insåg att det skulle bli för svårt för mig att göra ett fullständigt Pong som kunde spelas över ett nätverk.

När jag började planera om tänkte jag på vilken sorts program som använde nätverk som jag kunde göra. Jag tänkte att någonting som var turbaserat hade varit lättare för mig. Då kommer programmet fungera på följande sätt: klienten rör sig, informationen skickas till servern, server tar emot information, server rör sig, information skickas till klienten. 
Programmet skulle kommunicera fram och tillbaka genom att det skickar någonting och sedan väntar tills det får någonting nytt. När jag tänkte på vilken typ av spel som skulle kunna använda ett sådant system tänkte jag något turbaserat där man rör någonting på skärmen. Jag kom sedan på att vi har gjort ett chatprogram tidigare som jag inte blev klar med, och att jag kunde göra det istället. 

Arbetet på chatprogrammet började med att jag kollade igenom vad jag behövde för att nätverket skulle fungera för att ansluta. Här är jag just nu. 

## Positiva erfarenheter

Det som gått bra i mitt projekt är nätverksdelen. Det känns som att det är ganska lätt att sätta upp så att två olika program kan ansluta till varandra genom en Client och en Server. Detta tror jag är eftersom jag hade en befintlig kod som jag fick ändra på.

Jag tycker även själv att det gått okej med att komma på hur jag ska ändra på arbetet för att göra det lättare för mig själv. Ett exempel är när jag kom på att jag kunde göra någonting turbaserat istället eftersom det var någonting jag arbetat med förr. 

## Negativa erfarenheter

Projektet har i mestadels gått mindre bra enligt mig. Det är på grund av att jag saknar förståelse över MVC samt att jag har svårt att komma på egna lösningar till det. När jag stöter på ett sådant problem så söker jag omkring och letar efter lösningar och hur andra löst det. Problemet med det är att mina kunskaper gällande själva kodandet är väldigt grundläggande så jag förstår inte riktigt vad koden gör och varför det är en lösning. Det innebär att jag antingen implementerar kod som jag själv inte förstår eller att jag inte kan få lösningen att fungera. Det är på grund av att jag inte vet hur jag ska anpassa koden till mitt eget projekt.

Jag tycker även att planeringen saknade väldigt många delar. Det är återigen på grund av att mina kunskaper samt min förståelse kring MVC. Jag visste inte vilka klasser jag behövde på grund av att jag inte visste hur saker skulle kommunicera med varandra eller vad de klasserna borde innehålla. Jag kan lista ut att jag behöver en "serverModel", men vad den ska användas till tycker jag är svårt att veta. Eftersom MVC står för Model, View, Controller, så innebär det att jag behöver dem. Jag förstår att min View kommer att visa all grafik, men sedan hur Model och Controller arbetar vet jag inte. Jag förstår att man delar upp programmet så att det ska vara mer effektivt och lättläsligt eftersom allt inte är samlat i en och samma klass.

En anledning till att jag inte förstår MVC så bra kan vara på grund av att jag inte vet exakt vad som behöver finnas i varje klass men även att jag inte förstår hur saker kommunicerar med varandra. En blandning av detta gör att jag fastnar i princip varje steg jag tar. Jag förstår vad programmet ska göra men hur jag kommer dit är väldigt svårt.

Ett sätt att undvika detta är nog att undersöka och försöka förstå arbetssättet jag ska använda innan jag försöker använda det. Först lära sig det och sedan använda det istället för tvärtom som jag försökt göra nu. 

## Sammanfattning

I helhet har projektet inte gått bra. Jag har haft väldigt svårt med att komma någonstans längre än att ansluta min klient och server till varandra. Jag skulle gärna ha gjort ett multiplayer spel som Pong över nätverk men med mina nuvarande kunskaper är det för svårt. 

Jag skulle säga att jag har lärt mig om att det är dumt att försöka arbeta med någonting innan man förstår konceptet. Det känns lite som barnleksaken då man ska passa former, jag försöker trycka in en kvadrat i hålet för triangeln. Det fungerar inte men jag försöker ändå. Jag har lärt mig om att arbetssättet jag arbetat på inte fungerar. Jag har även lärt mig om att planeringar är väldigt viktiga, eftersom det är lätt att man tappar bort sig och inte vet vad man behöver om man inte planerat tillräckligt bra. Det hade dock varit lättare att planera om jag hade förståelse för vad som behövdes. 

Min produkt är inte färdig så den har många utvecklingsmöjligheter. 