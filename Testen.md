# Tabben

Ik wilde ervoor zorgen dat ondanks de verschuivende elementen het correct gebruikmaken van tabben mogelijk maken. Dit heb ik onder andere met `visibility: hidden` voor mekaar gekregen. En zodra het betreffende element (`#chatroom` of `#open-chat-button`) de class `.appear` heeft gekregen, wordt het vervangen met `visibility: visible`. 

# Code design review

Hiervoor wil ik graag verwijzen naar de ontvangen [Issue's](https://github.com/tom-2810/my-first-chatroom/issues). De onhandige knop zo laag op het scherm vond ik ook erg hinderlijk. Tijdens CSSDAY zag ik iets voorbijkomen als `dvh`. Dit heb ik genoteerd en later uitgeprobeerd. Hierdoor blijft de knop in beeld, zelfs wanneer op mobiel de adres balk de viewport verdrukt.
Verder heb ik de issue rondom gebruikersnaam aangepakt. Zie de onderstaande code:

```js
let usernameInput = document.querySelector('input[name="username"]')
let avatarColorInput = document.querySelector('input[name="avatar-color"]')
let messageInput = document.querySelector('input[name="message"]')

// Luister naar het submit event
document.querySelector('form').addEventListener('submit', (event) => {
  event.preventDefault()

  // Als er überhaupt iets getypt is
  if (messageInput.value) {
    // Stuur het bericht naar de server
    ioServer.emit('message', { message: messageInput.value, username: usernameInput.value, avatarColor: avatarColorInput.value })

    // Leeg het form field
    usernameInput.parentElement.setAttribute('hidden', '')
    avatarColorInput.parentElement.setAttribute('hidden', '')
    messageInput.value = ''
  }
})
```

Hiermee laat ik de onnodige velden verdwijnen én worden ze genegeerd door screenreaders.

# User testing

Ook heb ik de chatroom link regelmatig rond gestuurd als grapje, waarna ik vervolgens feedback kreeg en toekomstige wensen, zoals een profielfoto.