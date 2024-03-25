# Analyse 🔎 
Met de leden die ook voor OBA werken hebben we gezamenlijk bij projectboard een aantal Userstory's toegevoegd waar we deze sprint aan kunnen werken. Ik heb besloten om met een [simpele Userstory](https://github.com/fdnd-agency/oba/issues/91) te gaan werken. Dit is om te voorkomen dat ik het te ingewikkeld voor mijzelf ga maken omdat ik de API data en de server om een GET of POST te creëren nog niet helemaal begrijp en daardoor het nog niet onder de knie heb. 

# Schetsen 🎨 
Ik heb 2 schetsen gemaakt waarbij ik met de eerst te werk ga. De tweede is als extra maar dat doe ik alleen als de eerste is gelukt.
De eerste schets die ik heb gemaakt is gebaseerd op de Userstory:
* Als gebruiker wil ik een boek op kunnen slaan zodat ik deze later terug kan vinden.
![IMG_20240322_130151_hdr~2](https://github.com/Einanas/interactive-functionality-web/assets/144671961/7beb034a-f4e0-4b40-af39-a8ac776d2d0b)
![IMG_20240322_130258_hdr~2](https://github.com/Einanas/interactive-functionality-web/assets/144671961/8f3a9313-8ef1-401a-870b-8f67c53109dc)

# Bouwen 👩‍💻 
Ik heb geprobeerd een begin te maken:

```html
<section>
  <% items.forEach(item => { %>
        <article>
          <div class="top">
          <img src="<%= item.afbeelding %>" alt="leesboek">
         </div>
      <div class="bottom">
        <p><%= item.title %></p> 
        <!-- <input type="checkbox" name="boek" id="opslaan"> -->
        <!-- <label for="opslaan">Opslaan</label> -->
        <label>
          <input type="checkbox" name="boek" id="opslaan">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 448 512">
               <path d="M256 80c0-17.7-14.3-32-32-32s-32 14.3-32 32V224H48c-17.7 0-32 14.3-32 
               32s14.3 32 32 32H192V432c0 17.7 14.3 32 32 32s32-14.3 32-32V288H400c17.7 0 32-14.3 
               32-32s-14.3-32-32-32H256V80z"/></svg>
        </label>
      </div>
    </article>
  <% }) %>
</section>```

Het probleem waar ik nu tegen aan loop is dat ik de afbeeldingen niet kan zien en alleen de alt attribuut te zien is op de browser als je het live zet op localhost. 

Ook heb ik geprobeerd de plusje na te maken zoals in de schetsen maar de stappen lopen nog niet helemaal soepel. Dus bij codereview heb ik een aantal tips gekregen die in de [Issues](https://github.com/Einanas/interactive-functionality-web/issues).

# Integreren
De website heeft eindelijk een link: