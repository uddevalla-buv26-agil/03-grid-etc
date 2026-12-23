# Workshop
## Animerad meny

I denna workshop ska vi använda positionering, och träna på att höja användarens upplevelse med animationer och skuggor.

**Redovisning**: Denna uppgift ska demonstreras för läraren under kursen. Du är ansvarig för all kod du har producerat. Var beredd på att svara på frågor om vad koden betyder, eller varför du har valt att göra på ett viss sätt. Sedan ska du lämna in länk till ditt publika GitHub-repo på Classroom.

**Uppdrag**: skapa en meny som man kan klicka på för att expandera. Menyn ska visas ovanpå sidan när den expanderas, i stället för att flytta på annat innehåll. Menyn ska innehålla flera alternativ.

| Utmaningar            | Verktyg              |
|-----------------------|----------------------|
| Ändra style vid klick | checkbox, label, `+` |
| Menyn ska expandera ovanpå annat innehåll | Positionering: relative och absolute. |
| Menyn ska animeras    | transition           |


**Strategi**: vi skapar en label och en checkbox, så att klick på label togglar checkboxen. Label behöver inte vara bredvid checkbox. Skapa ett element för menyn, som ligger precis efter checkboxen. Då kan den stylas med `:checked`.

Använd relativ och absolut positionering i kombination för att lägga menyns innehåll ovanpå resten av sidan. Lägg på en skuggeffekt på menyn så att den ser ut att sväva en bit över sidan. Animera övergången.

---

Tips! CSS-egenskaper du *kan* ha användning för:

+ margin, padding, border, border-radius
+ position
+ height
+ overflow-y
+ display
+ flex-direction
+ box-shadow
+ transition
+ transform
+ transform-origin
+ cursor
+ interpolate-size eller grid-template-row

*interpolate-size stöds inte av alla moderna webbläsare än. (2026-12-23)*