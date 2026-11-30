# Buggjakt: logg

Appen har **elva buggar**. Några syns som röda tester, andra syns bara om du läser koden, provar appen eller använder DevTools. Skriv en rad per bugg du hittar. Gör två omgångar: först prova och felsöka, sedan läsa koden.

Step 1:

- User can not see the selected items in the cart.
- User can not remove the selected items in the cart.
- Summa calculation is wrong, always show 0.
- Showing wrong content with Bara vegetariskt filter.
- Missing send button for the message.
- 'Lagt i korgen' at the bottom of the page

## Omgång 1: prova och felsök (20 minuter)

Tid start: \_**\_ Tid slut: \_\_**

| #   | Symptom (vad såg du?)                              | Fil och rad   | Hur hittade du den? (test, DevTools, läsning) | Rättad? |
| --- | -------------------------------------------------- | ------------- | --------------------------------------------- | ------- |
| 1   | Showing wrong content with Bara vegetariskt filter | filter.ts : 5 | reading                                       |         |
| 2   | Type error                                         | korg.ts : 10  | reading                                       |         |
| 3   | Wrong 'Lagt i korgen' at the bottom of the page    | main.ts : 42  | reading                                       |         |

Antal buggar jag hittade i omgång 1: 3

## Omgång 2: läs koden (20 minuter)

Tid start: \_**\_ Tid slut: \_\_**

| #   | Symptom eller misstanke                        | Fil och rad  | Bekräftat med test eller DevTools? | Rättad? |
| --- | ---------------------------------------------- | ------------ | ---------------------------------- | ------- |
| 1   | Format price shows to digits for integer value | pris.ts : 3  | test                               |         |
| 2   | 'helg' is always true                          | tider.ts : 5 | test                               |         |
| 3   | Original list is modified                      | krog.ts : 15 | test                               |         |
| 4   | Total price calculation is incorrect           | korg.ts : 24 | test                               |         |

Antal nya buggar jag hittade i omgång 2: 4

## Så hittade jag dem (strategi)

Vilka metoder fungerade bäst? (Rödgröna tester? Console? Network? Läsa koden?)

## Ett test per bugg

Pekar på vilket test i src/tests-egna.ts som visar varje bugg (rött före, grönt efter):

| #   | Test |
| --- | ---- |
| 1   |      |

## Reflektion

Vilken bugg var svårast att hitta, och varför? Vilken hade du aldrig hittat utan verktyg?
