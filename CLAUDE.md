# give-me-recipe-now

En webbsida som slumpar fram ett recept åt personer som har beslutsångest över vad de ska äta.

## Så fungerar det

1. Användaren klickar i vad hen är sugen på, till exempel kyckling eller vegetariskt.
2. Sidan slumpar fram ett recept som matchar valen.
3. Användaren kan slumpa igen. Preferenserna väljs för varje slumpning och är inte en fast inställning.

## Grundbegrepp

- **Recept**: lagras i en databas och är det som slumpas fram.
- **Tagg**: kategoriserar recept, till exempel `kyckling` eller `vegetariskt`. Ett recept kan ha flera taggar.
- **Preferens**: en tagg som användaren har valt inför en slumpning. Om flera preferenser är valda måste receptet matcha alla, till exempel både `kyckling` och `snabbt`.

## Riktlinjer

- Håll gränssnittet enkelt. Målgruppen har svårt att bestämma sig, så undvik att lägga till fler val och steg än vad som behövs.
- Visa ett förslag, inte en lista att välja ur.

## Teknik

Projektet är litet och körs lokalt.

- **Frontend och backend**: Next.js (React) med TypeScript, i ett och samma projekt.
- **Databas**: SQLite.
- **Databaskoppling**: Prisma.

## Arbetsregler

- Ändra inte beroenden utan att fråga.
- Lägg inte till kod direkt i `main`, utan skapa nya brancher att arbeta i.
- Committa inte kod utan att fråga.
- Radera eller återställ inte databasen utan att fråga. Det gäller även när Prisma föreslår det vid schemaändringar.
- Skriv läsbar kod: beskrivande namn, små funktioner och kommentarer bara när de förklarar varför.
- Skriv kod på engelska och gränssnittstext på svenska.
- Håll lösningen enkel. Bygg bara det som efterfrågas, utan extra funktioner eller abstraktioner för framtida behov.
- Skriv tester för slumpning och filtrering. Viktigast är att receptet matchar alla valda preferenser och att noll träffar hanteras.
- Kontrollera att koden fungerar innan den kallas klar. Kör bygge, lint och tester, och säg till om något inte gick att köra.

## Status

Projektet är i startfasen och har ingen kod ännu. Tekniken är vald men grundprojektet är inte uppsatt.
