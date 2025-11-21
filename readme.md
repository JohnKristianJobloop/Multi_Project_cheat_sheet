Start med en tom mappe, som ikke ligger inni en annen prosjektmappe, eller en annen git repository.

Når vi lager flere prosjekter som skal snakke sammen i C#, er det ofte lurt å generere SolutionFilen (en fil som hjelper VS code å organisere koden vår) først.

```bash
dotnet new sln
```

Det neste vi bør gjøre er å Åpne solution i VSCode sin C# extension. Vi gjør dette ved å høyreklikke på sln filen, og velger Open Solution. 

Vi har dermed tilgang til Solution Explorereren vår, og vi kan bruke UI der, for å opprette nye prosjekter ganske lett. 

Vi kan også gjøre det via CLI terminal verktøy, men da må vi først ha et godt hode for folder organisasjon, for CLI hjelper oss ikke direkte, like mye som Solution Exploreren gjør. 

For å knytte et prosjekt til en solution fil, må vi generere det i samme mappekontekst som sln filen eksisterer i. 

Pass på at vscode sin terminal refleketerer mappestrukturen din. 

Når vi lager nye prosjekter via CLI, bør disse legges i undermapper, via -o (output) flagget. Vi kan lage et console prosjekt via cli

```bash
dotnet new console -o ConsoleApp
```
Navnet etter -o er navnet på prosjektet du vil starte. 

Etter dette må vi knytte prosjekte til sln filen direkte, det kan vi gjøre ved å si via CLI at sln filen skal vite om prosjektmappen. 


```bash
dotnet sln add ConsoleApp
```

Legg merke til at jeg bare trenger å peke på undermappen, dotnet CLI finne prosjektfilen som ligger der selv. 

Hvis de underliggende prosjektene Også trenger å vite om hverandre, kan den referansen OGSÅ gjøres via Solution Exploreren veldig lett.

Høyreklikk på prosjektet der du trenger å referere til et annet prosjekt
Velg Add Project Reference, og velg prosjektet du vil referere. 

Namespacet i prosjekte du la til, er nå tilgjengelig i prosjektet du høyreklikket på. 

Du trenger bare (og det er annbefalt at) å referere en vei. 

Vi kan også gjøre dette via CLI verktøy

```bash
dotnet add Tests reference ClassLibrary
```

Her tillater vi at namespacet i ClassLibrary, også skal være tilgjengelig i Tests prosjektet. Vi bør ikke gå andre veien. Men det er veldig skjeldent (om aldri) at et klassebibliotek trenger å vite noe som helst av et test prosjekt. 

Hvis vi husker tilbaek til Separation of Concern, så gjelder dette også for prosjekter. Classebiblioteket skal ikke ha noe formening om hvordan det blir testet, det er ikke classebiblioteket sitt ansvar. 

I Console Appen vår, lastet vi og ned en pakke som heter bogus.

[Nuget link til bogus pakken](https://www.nuget.org/packages/bogus)

[github link til bogus pakken](https://github.com/bchavez/Bogus/)

Bogus lar oss sette regler for, så generere falske utgaver av, klassene vi lager. 

Det lar oss generere store mengder falsk data basert på modellene vi har, til f.eks testing av modellene våre. 

For å installere pakken, annbefaler jeg å gjøre dette via CLI verktøyet:

```bash
cd ConsoleApp
dotnet add package bogus
cd ..
```

Legg merke til vi må change directorie inn i prosjekt mappen, for at dette skal fungere. Jeg legger så til bogus mappen, og change directorier ut igjen.

Se et eksempel  fra bogus sin github, kjøre i ConsolApp, ved å kjøre 

```bash
dotnet run --project ConsoleApp
```