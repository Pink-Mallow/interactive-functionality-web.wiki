# Bouwen 👩‍💻 
Ik heb eindleijk het probleem opgelost met de afbeeldingen van de boeken:
```html
<section>
  <% items.forEach(item => { %>
        <article>
          <div class="top">
            <img src="https://fdnd-agency.directus.app/assets/<%= item.afbeelding %>" alt="leesboek">
          </div>
          <div class="bottom">
            <p>
              <%= item.title %>
            </p>
            <label>
              <input type="checkbox" name="boek" id="opslaan">
              <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 448 512">
                <path d="M256 80c0-17.7-14.3-32-32-32s-32 14.3-32 32V224H48c-17.7 0-32 14.3-32 
                       32s14.3 32 32 32H192V432c0 17.7 14.3 32 32 32s32-14.3 32-32V288H400c17.7 0 32-14.3 
                       32-32s-14.3-32-32-32H256V80z" />
              </svg>
            </label>
          </div>
        </article>
  <% }) %>
</section>
```

Om de specifieke oplossing code te laten zien bedoel ik deze:
```html
 <img src="https://fdnd-agency.directus.app/assets/<%= item.afbeelding %>" alt="leesboek">
```
Wat ik heb geleerd hiervan (met behulp van een medestudent natuurlijk en gelukkig 💪 ) is dat als ik de volgende keer de data wil ophalen, in dit geval van de afbeeldingen, moet ik eerst via de server een API link van OBA hebben:
```javascript
const apiUrl = 'https://fdnd-agency.directus.app/items/oba_item'
```
Vervolgens om de code op te halen via GET route: 
```javascript
app.get('/', function(request, response) {
    fetchJson('https://fdnd-agency.directus.app/items/oba_item').then((items) => {
        response.render('index', {           
            items: items.data /*hier zeg ik dat iedereen getoond moet worden*/
        });
    })
})
``` 

Nu kan ik eindelijk verder met de html om de afbeeldingen op te halen en dat moet en 2 stappen:
1. We gebruiken natuurlijk ```<img src="">``` voor afbeeldingen maar we hebben de link van de API bron, in dit geval de link van directus voor OBA. Maar omdat we de afbeeldingen willen hebben moeten we de assets hebben en ziet het er zo uit:
```html
<img src="https://fdnd-agency.directus.app/assets">
```
1. Als je nu localhost opzet dan werkt het nog niet want we hebben de data nog niet opgehaald en dit moet achter de link ```<%= item.afbeelding %>```. Nu moet je het samenvoegen:
```html
<img src="https://fdnd-agency.directus.app/assets/<%= item.afbeelding %>">
```

Tegelijker tijd heb ik ook geprobeerd onnodige dingen weg te halen en de code semantischer te maken 😃.




# Integreren 🧷 
De website heeft eindelijk een link: [interactive-functionality-web](https://interactive-functionality-web.onrender.com/)