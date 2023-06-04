# Opzetje

Ik gebruik het opzetje van Justus en gebruik het ejs framework. En door middel van routing stuur ik de gebruiker naar de chatroom. En als de url niet bestaat verwijs ik deze door naar een 404 pagina.

```js
// Routing met fallback naar 404 pagina
app.get('/', (req, res) => res.render('chatroom'))
app.get('*', (req, res) => res.render('404'))
```

# Extra functionaliteiten

Om het hebben van een username mogelijk te maken, geef ik deze mee met ieder bericht. Dit zou vast beter/slimmer kunnen, maar het viel mij op dat de client soms wordt gedisconnect (misschien ligt dit aan Adaptable).

## Status

Ook leek het me leuk om een soort visuele online status te geven aan de gebruikers. Een gekleurd bolletje zou mooi zijn. Ik heb hiervoor gebruik gemaakt van het disconnect event van een gebruiker. Vervolgens stuur ik het clientId naar de lokale client, als een heads-up. Daarna toggled het een `online` class, zodat de status bolletjes van ieder bijbehorend bericht veranderd.

```js
  // Luister naar een disconnect van een gebruiker
  client.on('disconnect', () => {
    // Log de disconnect
    console.log(`user ${client.id} disconnected`)

    let data = { client: client.id }

    ioServer.emit('status', { ...data })
  })
})
```

```js
// Luister naar status
ioServer.on('status', (statusOfClient) => {
  let disconnectedClient = statusOfClient.client;

  document.querySelectorAll(`li#${disconnectedClient} .status`).forEach(messageStatus =>
    messageStatus.classList.toggle('online')
  )
  console.log(disconnectedClient)
})
```

## Ik?

Vaak kan je onderscheid zien in een chat tussen je eigen berichten en die van anderen. Dit heb ik opgelost door het clientId vanuit het ontvangen bericht te vergelijken met het lokale Id. Als deze gelijk is betekent het dat het bericht van ons afkomstig is, dus krijgt deze een `me` class, zodat dit bericht verschuift word.

```html
<li id="${message.client}" class="${message.client == ioServer.id ? "me" : ""}">
```

## Datum & Tijd

Om een datum en tijd toe te voegen aan een bericht heb ik het Date() object ingezet. Deze werkt volledig lokaal waardoor de tijd altijd correct is.

```js
const date = new Date();
let day = date.getDate();
//enz...
```
```html
<div class="date-time">
   ${day}-${month}-${year} ${time}
</div>
```