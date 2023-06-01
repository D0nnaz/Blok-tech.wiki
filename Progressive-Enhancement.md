
Progressive enhancement is een aanpak in webontwikkeling waarbij een website of webapplicatie ontworpen wordt zodat deze werkt met of zonder bepaalde technologieën, zoals JavaScript, CSS of afbeeldingen. Deze aanpak zorgt ervoor dat de kerninhoud en functionaliteit voor alle gebruikers toegankelijk zijn, ongeacht hun apparaat, browser of netwerkcondities.

Er zijn veel chatcomponenten beschikbaar in de praktijk die kunnen worden aangepast aan de vereisten van de matching applicatie. Enkele voorbeelden zijn Facebook Messenger, WhatsApp, Slack en Discord.

Als JavaScript is uitgeschakeld, moet de chatcomponent nog steeds degraderen naar HTML en CSS. Gebruikers kunnen worden doorgestuurd naar een niet-JavaScript-versie van de chatinterface. Je kan server-side scripting gebruiken d.m.v. PHP of Python (weet niet of dit mag). Anders kan je websockets vervangen door traditionele HTTP-requests.  Het is essentieel om ervoor te zorgen dat de kernfunctionaliteit beschikbaar en toegankelijk blijft voor alle gebruikers, ongeacht hun technologische beperkingen.

![Pasted Graphic](https://user-images.githubusercontent.com/92280247/233804980-9dbd44fe-8b77-4aee-aee7-42f28b5253ce.png)
Dit is WhatsApp. Het ziet er niet uit, maar het werkt wel.

￼
![Schermafbeelding 2023-04-22 om 22 15 54](https://user-images.githubusercontent.com/92280247/233805064-fb9a676e-8812-4721-83e4-fba0682e94f9.png)
Dit is Discord.

Iets wat ik wel anders wil doen in mijn applicatie is duidelijk maken waarom er minder functionaliteiten zijn of er lelijker uitziet. Ik wil iets van een duidelijke melding dat de JS aangezet moet worden. 
***


In mijn chatfunctie wanneer JavaScript is ingeschakeld, kun je berichten verzenden en ontvangen die worden weergegeven op het scherm. Als JavaScript is uitgeschakeld, kan je nog steeds berichten sturen naar de server en die komen in de database terecht, alleen zie je die berichten op dat moment niet in beeld, omdat daar een waarschuwing staat dat je je JavaScript aan moet zetten. Als je dat doet komen alle eerder gestuurde berichten ook gewoon weer in beeld. Voor de rest werkt de login feature en de rest van de app precies hetzelfde zonder JavaScript. Als de CSS uit staat werkt ook alles nog, alleen ziet het er uiteraard niet zo mooi uit. 


https://github.com/D0nnaz/Blok-tech/assets/92280247/ac76b9e8-faf8-419b-8be1-8aa078d8c748





https://www.w3schools.com/tags/ref_httpmethods.asp
https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/Writing_WebSocket_client_applications#making_your_chat_application_work_without_javascript
https://ktor.io/docs/creating-web-socket-chat.html#prerequisites
https://medium.com/@bootcampmillionaire/what-i-learned-about-websockets-by-building-a-real-time-chat-application-using-socket-io-3d9e163e504