Fenna de Wilde 
Momenteel werkzaam bij bakken en baeck 
Dit is een noorse tech-driven design studio 

Ook gewerkt bij build in amsterdam 
Voornamelijk e-commerce 

Gemaakte sites;
Land of Ride x Bia 
moooi x Bia 
phantom x BB -> icoontje heeft een vriendelijke uitstraling, toegankelijk voor mensen die nog niet zoveel weten van crypto. 

Toegankelijkheid erg belangrijk, ik werk omgeving wordt er niet veel aandacht aan besteed. 

gebruikt op website
- nextJS + typescript 
- emotion
- vercel 
- sanity 
- framer motion 

wat is er gebruikt voor phantom website om het toegankelijk te maken:
- focus state for keyboard gebruikers -> focus states geven visuele feedback 
:focus-visible: not (.custom-focus) -> alleen met tab zichtbaar en niet met hover state 
consistentie hierin is belangrijk 

- aria attributes -> geven aanvullende informatie 
aria-label -> geeft een label een beschrijvende tekst die geen zichtbaar label hebben 
aria controls -> wordt gebruikt om een bedieningselement te koppelen aan 
aria expanded -> attribuut geeft de status aan van een element dat kan worden uitgeklapt en ingeklapt
arie live -> vertelt de screenreader om dynamische veranderingen aan te kondigen, kent 3 waardes: off, polite, assertive 
aria atomic -> gaat vaak samen met live ; kent twee waardes; false en true 

carousels 
moet een role = 'region' hebben, een aria-roledescription en een aria-labelledby of aria-label 
slide: role = 'group', aria-roledescription = 'slide' 
als slide sniet zichtbaar zijn, moeten deze verborgen worden -> aria-hidden = 'true', moet tabindex = '-1' meegeven 
geen list items gebruiken voor je carousel (gebruik div) -> kondigt alleen zichtbare list items aan, plus screenreader weet niet wat het huidige item is 
controls moet een role = 'group' hebben 

focus guards en esc key configuratie voor modals en overlays 

kleurcontrast 
belangrijk voor die beperkt zicht hebben 

juiste lettergroottes 
minimaal 16px 

lijn lengtes 
regellengte van 50 tot 75 tekens 

all text is voor mensen die de afbeeldingen niet kunnen zien -> afbeelding wordt omschreven ; vermijd 'afbeelding van' aan het begin van alt text

semantische code 
gebruik nav 
van h1 tot h6
