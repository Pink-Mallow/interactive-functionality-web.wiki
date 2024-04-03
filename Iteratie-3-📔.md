# Schetsen
Aan de hand van deze schetsen met behulp van Krijn kan ik eindelijk werken met EJS, POST en ```form```.
### UML schets
![IMG_20240403_145641~2](https://github.com/Einanas/interactive-functionality-web/assets/144671961/b8f6294e-cdac-4ada-a694-32f8e8956c73)
ionality-web/assets/144671961/5d035c72-4ddf-4a2e-b595-6f44a2514468)
### Post/breakdown schets
![IMG_20240403_145641~3](https://github.com/Einanas/interactive-functionality-web/assets/144671961/120295bc-9916-4a13-bbb6-6a47bcd6c675)


# Bouwen
Een GET maken is gelukt:
```javascript
// Home pagina
app.get('/', function(request, response) {
    fetchJson('https://fdnd-agency.directus.app/items/oba_item').then((items) => {
        response.render('index', {           
            items: items.data, /*hier zeg ik dat iedereen getoond moet worden*/
            savedItems: savedItems
        })
    });
})

// Boeken Pagina
app.get('/boeken', function(request, response) {
    fetchJson('https://fdnd-agency.directus.app/items/oba_item').then((itemsDataUitDeAPI) => {
        response.render('boeken', {
            
        })
    });
})

// Boeken ID (Pagina waar alle boeken zijn opgeslagen (zie het als favorieten lijst))
app.get('/boeken/:id', function(request, response) {
    fetchJson('https://fdnd-agency.directus.app/items/oba_item' + '?filter={"id":' + request.params.id + '}').then((itemsDataUitDeAPI) => {
        response.render('detail', {
            
        })
    });
})
```



 Ik heb eindelijk pagina's gemaakt en links:
![image](https://github.com/Einanas/interactive-functionality-web/assets/144671961/17139bcb-2726-4b12-bb05-8bc5b294aa0f)
* ```index.ejs``` moet de homepagina voorstellen;
* ```boeken.ejs``` moet de boeken pagina voorstellen waar je alle boeken te zien krijgt;
* ```detail.ejs``` moet de opgeslagen pagina voorstellen waar alle opgeslagen items komen te staan.

```html
<a href="/boeken/<%=item.id%>">
<form method="post" action="/boeken/<%=item.id%>">
```
Wat je hier dus ziet is dat ik nieuwe ejs heb gemaakt en vervolgens in de ```<a>``` en in de ```<form>``` een link heb gebruikt ```/boeken/<%=item.id%>``` die verwijst naar de pagina van die ```boeken.ejs```. 


Ook heb ik een button in een form gemaakt. Ik heb met behulp + uitleg van Krijn een ```form``` gemaakt in plaats van ```label``` voor het opslaan van een item. Ik gebruikte eerst een ```label``` met daarin ```inputtype="checkbox"``` maar heb geleerd dat het onhandig en teveel werk wordt om mee te werken dus heb ik het zo gemaakt:
```html
<!-- Form voor opslaan knopje met svg -->
        <form method="post" action="/boeken/<%=item.id%>">
          <button name="savedItems">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 448 512">
              <path d="M256 80c0-17.7-14.3-32-32-32s-32 14.3-32 32V224H48c-17.7 0-32 14.3-32 
                       32s14.3 32 32 32H192V432c0 17.7 14.3 32 32 32s32-14.3 32-32V288H400c17.7 0 32-14.3 
                       32-32s-14.3-32-32-32H256V80z" />
            </svg>
          </button>
        </form>
```
Dit zal het werken met de server/data veel gemakkelijker maken dan voorheen.


Volgende stap is een array/object maken om een post te creëren voor het opslaan knopje. Ik had een begin gemaakt:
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
Maar ik was het al snel weer kwijt hoe ik verder moet omdat ik het concept van POST creëren nog niet goed begrijp. Ik heb als voorbeeld gekeken naar Krijn hoe hij het deed met "squadpage" (opdracht van Sprint 7) maar ben er nog niet helemaal zeker van:
```javascript
// Maak een POST route voor de index
app.post('/', function(request, response) {
  // Voeg het nieuwe bericht toe aan de messages array
  messages.push(request.body.bericht)


  // Redirect hierna naar de homepage
  response.redirect(303, '/')
})
```
Ik denk dat als ik dit moet vergelijken met wat ik heb dat ik de ```app.post()``` moet toevoegen om voor de array/object om het te linken naar die opgeslagen pagina.

