# Welke pagina ga je redesignen?
Voor Enrise moet er dus een pagina opniew moeten ontworpen die goed bij de huisstijl past van het bedrijf. Ik heb voor deze opdracht het onderstaande voorbeeld genomen: 

![image](https://github.com/SamaraFellaDina/the-startup-responsive-interactieve-website/assets/144009778/a3988871-e9cd-4e2f-8507-f688a5167724)

[Link naar het voorbeeld](https://info.enrise.com/longread-achter-de-schermen-van-een-app?_gl=1*19irve2*_ga*NDMxMTQyMDY3LjE3MDQ3MDkxMzI.*_ga_2W48PXQEV3*MTcwNDk4MzQ0Ny4xMC4xLjE3MDQ5ODM0NjQuNDMuMC4w)

## Wat valt je op aan de huidige pagina?
* Het past niet zo goed bij de huisstijl van Enrise
  * Hieronder zie je de twee websites naast elkaar. De "whitepaper download page" die ik opnieuw ga vormgeven staat links. De originele site van Enrise staat rechts.

![image](https://github.com/SamaraFellaDina/the-startup-responsive-interactieve-website/assets/144009778/7b15017b-33e3-4644-9a5b-8082db7501af)

* Verschil in: 
  * Typografie
  * Kleurgebruik
  * Headers


# Mobile first
Tijdens het bouwen van een ontwerp kan je verschillende manieren gebruiken om een ontwerp goed te organiseren. 

1. [Zet de pagina op met de HTML elementen en echte content](https://github.com/SamaraFellaDina/the-startup-responsive-interactieve-website/wiki/Bouwen#zet-de-pagina-op-met-de-html-elementen-en-echte-content)
2. [Style eerst een one-colomn-layout in de huisstijl](https://github.com/SamaraFellaDina/the-startup-responsive-interactieve-website/wiki/Bouwen#zet-de-pagina-op-met-de-html-elementen-en-echte-content)
3. [Gerbuik een media-query voor een breakpoint, stijl de layout en zorg voor een vloeiende overgang. ]
4. [Daarna enchancen.]

## Zet de pagina op met de HTML elementen en echte content
Allereerst de HTML ingericht en dit geinspireerd vanuit de schets mee. Daarmee is er gekeken naar hoe ik de vormgeving precies moest opstellen. 

Waardoor het ontwerp er eerst zo uit zag:

![image](https://github.com/SamaraFellaDina/the-startup-responsive-interactieve-website/assets/144009778/0c5ccd95-882c-4d77-8112-8e2d1a6af46b)

## Style eerst een one-colomn-layout in de huisstijl
### Wat is belangrijk om in te voegen voor het maken van de huisstijl?
* Kleuren importeren
  *   Deze in de `root` plaatsen. 
* Eventuele andere content plaatsen
  *   foto's 
  *   fonts
  *   logo's
  *   iconen

#### Importeren van de fonts

#### root goed invoegen
Ik had gekeken naar het voorbeeld van FDND, deze zag er als volgt uit:

```css
   --white: #fff;
   --blueberry: #050542;
   --turquoise: #66e5bf;
   --lavender: #a675f5;
   --attention: #050542;
   --attention-background: #05054233;
   --call-to-action: #fffc86;
   --rounded: .4rem;
   --pilled: 1.4rem;
   --shadow: .3rem;
   --border: .15rem;
```

Ikzelf had de kleuren van Enrise in de `:root` geimplenmenteert van het project

```css
    --primairy-yellow: #F2A900;
    --primairy-light-yellow:#FDF2D9;
    --primairy-black: #000;

    --gray-light: #C8C9C7;
    --gray-regular:#75787B;
    --gray-dark:#53565A;
```

#### @Font-face invoegen
Natuurlijk is het belangrijk om de juiste fonts in te voegen. Het valt me verder op de Enrise in hun eigen site een ander gedrag heeft bij het gebrui van typografie wanneer je die vergelijking ziet, daarom wil ik dat in dit ontwerp meenemen. 
```css
@font-face {
    font-family: "DM Sans";
    src: 
    url('/assets/fonts/DMSans/DMSans_24pt-Regular.ttf')format('truetype');
}

@font-face {
    font-family: "Crimson text";
    src: 
    url('/assets/fonts/CrimsonText/CrimsonText-Regular.ttf')format('truetype');
}

```

#### Form invoegen
Ik heb ook een form ingevoegd, aangezien je straks alle de essentiele info moet kunnen invoegen.


```html
        <section class="download-form">
            <div>
                <h2>Download de longread</h2>

                 <form>
                    <ul>
                        <li>
                            <label for="email">E-mail
                                <input type="email">
                            </label>
                            <br>
                        </li>
                        
                        <li>
                            <label for="pnumber">Telefoonnummer
                                <input type="number">
                            </label>
                            <br>
                        </li>

                        <li>
                            <label for="work-function">Wat is je functie?
                                <input type="text">
                            </label>    
                            <br>
                        </li>
                    </ul>
                </form>
                <div>
                    <button>Download longread</button>
                    <button class="privacy">Privacybeleid</button>
                </div> 
            </div>
        </section>
```
#### Ontwerp

Uiteindelijk heb ik de gehele pagina opgemaakt. 

![image](https://github.com/SamaraFellaDina/the-startup-responsive-interactieve-website/assets/144009778/e10029ab-22f3-4791-a254-a86811973286)

##### Hoe heb je het grid opgemaakt?
Ik heb gemaakt van flex-box en daardoor de opmaak gemaakt.

```css
main {
    display: flex;
    flex-direction: column;
    align-items: center;  
    flex-wrap: nowrap;
    gap: 2em;

}
```




## Gerbuik een media-query voor een breakpoint
Nu is het belangrijk om een `@media-query` in te voegen aan de code. 

