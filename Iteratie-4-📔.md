# Feedback
Ik had deze code laten zien aan Krijn om te weten of ik goed op weg was met de **Array**:
```javascript
let savedItems = [{name: "Lord of the rings And the fellowship of the ring", type: "book", id: "2"},
                  {name: "Lord of the rings The two towers", type: "book", id: "3"}, 
                  {name: "Het leven van een loser ", type: "book", id: "4"},
                  {name: "Percy Jackson en de Griekse goden", type: "book", id: "5"},
                  {name: "Vind je ikigai", type: "book", id: "6"},
                  {name: "Rich dad poor dad", type: "book", id: "7"},
                  {name: "Fantasia  / Geronimo Stilton", type: "book", id: "8"},
                  {name: "Maneki neko :Het Japanse geheim voor voorspoed en geluk", type: "book", id: "10"},
                  {name: "No Plan B", type: "book", id: "12"},
                  {name: "Murder on the Orient Express", type: "book", id: "20"},
                  {name: "The Da Vinci Code", type: "book", id: "26"},
                  {name: "It ends with us", type: "book", id: "31"},
                  {name: "Too Late", type: "book", id: "32"},
];
```

Ik had het bijna goed: de ```name``` en ```type``` waren niet nodig, alleen de ```ID```:
```javascript
let savedItems = [2, 3, 4, 5, 6, 20, 26, 31, 32];
```

En de POST van de vorige Iteratie die ik als voorbeeld liet zien had ik veelste ingewikkeld voormijzelf gemaakt. Het was zo simpel als dit:
```javascript
// Maak een POST route voor de index
app.post('/boeken/:id', function(request, response) {
    // Voeg het nieuwe bericht toe aan de messages array
    savedItems.push(Number(request.params.id))
  
    // Redirect hierna naar de homepage
    response.redirect(303, '/')
  })
```
Ik moest alleen de link invullen tussen de ' ' , savedItems is voor de Array en (Number(request.params.id)) is voor als ik druk op de opslaan knopje dat het op basis van ID wordt opgeslagen. Zonder de (Number) zou het een String worden maar we willen speciek de nummer hebben van de ID van de boeken.

Maar goed nieuws, het knopje van opslaan werkt eindelijk!!!

# Bouwen
CSS

# Testen
Dit is zero state.
![image](https://github.com/Einanas/interactive-functionality-web/assets/144671961/684cf6c6-95ae-403d-93ba-51d266af9951)

Als je een leesboek wilt opslaan druk je op het plusje en dan zie je een check als indicatie dat het opgeslagen is:
![image](https://github.com/Einanas/interactive-functionality-web/assets/144671961/09b778c2-a145-449f-8f4f-509e815851ed)

