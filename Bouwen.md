## Opzet structuur en MQTT

Om te beginnen moest ik als eerst het project opzetten met de benodigde bestanden en code. De structuur is hetzelfde als eerdere server-side sprints namelijk doormiddel van node, express en ejs. Nadat ik de bestanden had opgezet naar mijn voorkeur met de minimum benodigde code, begon ik met het implementeren van MQTT, het grootste deel van de interactie. MQTT word geinstalleerd via NPM en moet verder verbonden worden met een broker, een server die alle berichten opvangt en verstuurt naar verbonden gebruikers. Door de meegeleverde artikelen te vinden kon ik al snel een verbinding opstarten tussen de broker en mijn browser, wel ging het een paar keer mis omdat de exacte opzet van de url maar op een bepaald aantal manieren kan.

```
const mqtt = require('mqtt')
const client  = mqtt.connect('mqtt://broker.emqx.io') -> const client  = mqtt.connect('ws://broker.emqx.io:8083/mqtt')

```

Om de verbinding te testen had ik server side een pub-sub functie opgezet gebaseerd op de aangeboden voorbeelden in de artikelen. Vervolgens gebruikte ik console.log om de responses te loggen. 

```
  client.on('connect', function () {
    client.subscribe('wled/9df798', function (err) {
      if (!err) {
        client.publish('wled/9df798', 'ON')
      }
    })
    client.subscribe('wled/9df798/api', function (err) {
        if (!err) {
          client.publish('wled/9df798/api', 'FX=23')
        }
      })
    client.subscribe('wled/9df798/col', function (err) {
        if (!err) {
          client.publish('wled/9df798/col', '#ffff')
        }
      })   
  })
  
  client.on('message', function (topic, message) {
    // message is Buffer
    console.log(message.toString())
    client.end()
  })
```

Dit gaf me zoals verwacht de 3 verschillende messages die ik had meegegeven in de publish. In dit geval was het meegegeven topic gebaseerd op een gegeven voorbeeld van een wled ID dat was aangeboden door de opdrachtgever. In een echte situatie zou dit topic ingevuld worden gebaseerd op data die word opgehaald uit een API. De messages die worden meegegeven zijn voorbeelden gebaseerd op de waardes die ik kon vinden in de voorbeeld API en de verwachte waardes van de toekomstige functies.

## MQTT naar client-side en eerste elementen

Ondertussen had ik een stand-up gehad met de opdrachtgever waarin ik mijn huidige code liet zien en hij me de feedback gaf dat ik de code van server-side naar client side moest verplaatsen aangezien de verbinding door meerdere clients gemaakt moet kunnen worden met allemaal hun eigen informatie, informatie die met eventlisteners wordt opgehaald en dus in client-side js gebruikt moest worden. Ik moest MQTT dus voor de client-side opzetten en volgde hiervoor hun officiele github pagina. Hier gaven ze verschillende manieren zoals browserify en webpack, beide manieren probeerde ik maar ze hadden allebei verschillende problemen waardoor het nooit helemaal lukte. Ik miste de hele tijd de tekst erboven die aangaf dat het ook via CDN kon, een veel makkelijkere oplossing in dit geval vooral voor een test project. Ik linkte het bestand dus via een nieuw script element en kon toen in de client side javascript gebruik maken van mqtt. De volgende stap was het opzetten van de verschillende elementen, gelukkig had ik al een breakdown schets gemaakt en dus alle benodigde elementen opgezocht. Om te beginnen gaf ik de meeste inputs en selects een placeholder value totdat ik de afhandeling van de API zou regelen.

```
    <section id="slidermain">
        <div id="bigcontainer">
        <div id="onswitch">
            <input type="checkbox" id="switch" />
            <label for="switch">Toggle</label>
        </div>
        <input type="text" data-coloris>

    <div>
        <input type="color" id="colorpicker" name="color"
               value="#ffffff">
               value="#34cfe07c">
        <label for="colorpicker">Choose color:</label>
    </div>


    <input type="range" min="0" max="255" value="100" id="rangeSlider">
    </div>
    <div id="selectlist">
        <select>
            <option>Preset 1</option>
        </select>
        <select>
            <option>Effect 1</option>
        </select>
        <select>
            <option>Palette 1</option>
        </select>
        <input type="number" placeholder="00.00" min="00.00" max="60.00">
    </div>
    <div id="textdisplayer">
        
    </div>
</section>
```

## Eventlisteners, nieuwe functionaliteit & API

Om de waardes van de gegeven inputs te gebruiken en te versturen over MQTT, moest ik uiteraard gebruik maken van verschillende eventlisteners om de veranderende waardes op te vangen. Door het topic te publishen volgens de documentatie samen met de value van de verschillende elementen, kon ik de meeste informatie loggen terwijl ik deze gebruikte.

```
colorpicker.addEventListener("input", () => {client.publish('wled/9df798/col', colorpicker.value);

onswitch.addEventListener('change', function() {
  if (this.checked) {
    client.publish('wled/9df798', "ON");
  } else {
    client.publish('wled/9df798', "OFF");
  }
});
```
Buiten de eventlisteners moest ik ook manier vinden om de gepublishde informatie te weergeven via tekst. Ik had in een ander project een soortgelijke functie gebouwd dus ik wist over het algemeen dat ik een element wou maken en de textcontent hiervan wilden veranderen naar 1 van de waardes. De eerste versie waar ik mee kwam was daarom ook dit:

```
function textinChat (element1){
  const textColor = document.createElement("p");
textColor.innerHTML = "User selected: " + element1.value;
document.querySelector("#textdisplayer").appendChild(textColor);
texter.scrollTop = texter.scrollHeight;
}
```

De functie werkte goed genoeg en liet alle messages zien als ik dit linkde aan een eventlistener functie. Het probleem was dat dit voor elke gebruiker alleen werkte als zij de actie namen en het onhandig was dat dit voor elke eventlistener moest. Met behulp van Krijn heb ik de functie dan ook omgegooid naar een functie die de gepublishde messages gebruikt als waarde om te weergeven in tekst. Ook gebrute ik de message als value om mijn mock led van kleur te laten veranderen als er een message werd ontvangen met een kleurcode.

```
function textinChat (color){
  const textColor = document.createElement("p");
textColor.innerHTML = "User selected: " + color;
document.querySelector("#textdisplayer").appendChild(textColor);
texter.scrollTop = texter.scrollHeight;
}

  client.on('message', function (topic, message) {
    textinChat(message);
      colorpreview.style.backgroundColor = message;

  })
```

Rond deze tijd kwam ik er helaas achter dat het onmogelijk is om de API te gebruiken zonder een werkende WLED. Na dit te bespreken met de opdrachtgever hebben we ervoor gekozen om verder te werken met een neppe API in de vorm van het aangegeven voorbeeld van WLED in een JSON bestand. Uiteraard kwam dit met zijn eigen moeilijkheiden maar na wat te googlen en meerdere keren op de oude manier te fetchen, ben ik er achter gekomen dat je via node json bestanden kan importeren als modules. Dit is dus wat ik heb gedaan waardoor ik de data kon gebruiken in mijn project.

```
import data from './public/exampleapi.json' assert { type: "json" };
app.get('/', function(req, res, next) {
    res.render('index', {data: data})
  });
```

## Gebruikers

De laatste functionaliteit die ik wilde toevoegen bestond uit een gebruikersweergave waarme je de huidig verbonden gebruikers zou kunnen zien in een lijst. Om te beginnen had ik usernames nodig voor alle gebruikers dus heb ik deze met behulp van Math.Random gerandomiseerd en automatisch gemaakt. Vervolgens gaf ik deze gebruikersnaam mee aan de opties die worden ingeladen zodra je verbind met MQTT.

```
const clientId = 'User_' + Math.random().toString(16).substr(2, 8)
    const options = {
      keepalive: 60,
      clientId: clientId,
      protocolId: 'MQTT',
      protocolVersion: 4,
      clean: true,
      reconnectPeriod: 1000,
      connectTimeout: 30 * 1000,
    }
```

Vervolgens moest ik een soortgelijke functie hebben die een verstuurd bericht zou kunnen weergeven in tekst. Door een nieuwe topic te maken voor de clientId en deze tijdens de eerste connect te versturen, kon ik redelijk makkelijk de gebruikers weergeven in hun aparte element.

```
    client.subscribe('status/client-display', function (err) {
        client.publish('status/client-display', clientId);

  const userD = document.createElement("p");
  userD.innerHTML = user;
  userDisplay.appendChild(userD);
}`

if(topic == "status/client-display"){
      userSetup(message);
    }
    else{
      textinChat(message);
      colorpreview.style.backgroundColor = message;
    }
```

