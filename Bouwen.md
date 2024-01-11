# Mobile first
Tijdens het bouwen van een ontwerp kan je verschillende manieren gebruiken om een ontwerp goed te organiseren. 

1. [Zet de pagina op met de HTML elementen en echte content]()
2. [Style eerst een one-colomn-layout in de huisstijl]
3. [Gerbuik een media-query voor een breakpoint, stijl de layout en zorg voor een vloeiende overgang. ]
4. [Daarna enchancen.]

## Zet de pagina op met de HTML elementen en echte content
Allereerst de HTML ingericht en dit geinspireerd vanuit de schets mee. Daarmee is er gekeken naar hoe ik de vormgeving precies moest opstellen. 

```html
<body>
    <header>
        <img src="assets\logo\Enrise logo color rectangle.svg" alt="Enrise Logo">
    </header>
    
    <main>
        <div>
            <h1>De CMS Keuzegids</h1>
            <button>Download</button>
        </div>

        <form>
            <h2>Download de gids</h2>
            <fieldset>Email</fieldset>
            <fieldset>Telefoonnummer</fieldset>
            <fieldset>Wat is je functie?</fieldset>
            <div>
                <button>Download keuzegids</button>
                <button>Privacybeleid</button>
            </div> 
        </form>

        <section>
            <article>
                <h2>Een subscribtion businessmodel</h2>
                <p>De selectie van een e-commerceplatfom kan lastig zijn. Keuzes te over en folders vertellen vaak maar het halve verhaal. Daarom hebben wij de belangrijkste e-commerce platformen voor jou vergeleken.</p>
            </article>

            <article>
                <h3>In deze keuzegids ontdek je:</h3>
                <ul>
                    <li>Wanneer je moet kiezen voor een plug-in, pakket, SaaS, PaaS of Framework</li>
                    <li>18 platformen vergeleken op de 10 kritische punten</li>
                    <li>Een overzichtelijke scorecard met de resultaten van alle platformen</li>
                </ul>
            </article>
        </section>
    </main>
    
</body>
```