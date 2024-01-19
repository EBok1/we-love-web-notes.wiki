## Fenna de Wilde 
Momenteel werkzaam bij bakken en baeck <br>
Dit is een noorse tech-driven design studio 

Ook gewerkt bij build in amsterdam <br>
Voornamelijk e-commerce 

Gemaakte sites;<br>
Land of Ride x Bia <br>
moooi x Bia <br>
phantom x BB -> icoontje heeft een vriendelijke uitstraling, toegankelijk voor mensen die nog niet zoveel weten van crypto. 

Toegankelijkheid erg belangrijk, ik werk omgeving wordt er niet veel aandacht aan besteed. 

gebruikt op website
- nextJS + typescript 
- emotion
- vercel 
- sanity 
- framer motion 

wat is er gebruikt voor phantom website om het toegankelijk te maken:
- focus state for keyboard gebruikers -> focus states geven visuele feedback <br>
:focus-visible: not (.custom-focus) -> alleen met tab zichtbaar en niet met hover state <br>
consistentie hierin is belangrijk 

- aria attributes -> geven aanvullende informatie 
aria-label -> geeft een label een beschrijvende tekst die geen zichtbaar label hebben <br>
aria controls -> wordt gebruikt om een bedieningselement te koppelen aan <br>
aria expanded -> attribuut geeft de status aan van een element dat kan worden uitgeklapt en ingeklapt <br>
arie live -> vertelt de screenreader om dynamische veranderingen aan te kondigen, kent 3 waardes: off, polite, assertive <br>
aria atomic -> gaat vaak samen met live ; kent twee waardes; false en true 

carousels <br>
moet een role = 'region' hebben, een aria-roledescription en een aria-labelledby of aria-label <br>
slide: role = 'group', aria-roledescription = 'slide' <br>
als slide sniet zichtbaar zijn, moeten deze verborgen worden -> aria-hidden = 'true', moet tabindex = '-1' meegeven <br>
geen list items gebruiken voor je carousel (gebruik div) -> kondigt alleen zichtbare list items aan, plus screenreader weet niet wat het huidige item is <br>
controls moet een role = 'group' hebben 

focus guards en esc key configuratie voor modals en overlays 

kleurcontrast <br>
belangrijk voor die beperkt zicht hebben 

juiste lettergroottes <br>
minimaal 16px 

lijn lengtes <br>
regellengte van 50 tot 75 tekens 

all text is voor mensen die de afbeeldingen niet kunnen zien -> afbeelding wordt omschreven ; vermijd 'afbeelding van' aan het begin van alt text

semantische code <br>
gebruik nav <br>
van h1 tot h6
