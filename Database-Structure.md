### What data types are you using based on your input fields?
De data types die ik gebruik zijn: <br>
* **username** en **password** in het inlogformulier: Dit zijn **strings**.
* **req.body.message **in het formulier voor chatberichten: Dit is ook een **string**.


### How did you structure your database (datamodel)?
**Database: chatlingo**

**Collectie "users":** Deze collectie wordt gebruikt om gebruikersinformatie (username & password) op te slaan. 

**Collectie "messages":** Deze collectie wordt gebruikt om chatberichten op te slaan. In de database staat het volgende:<br>
**chatName:** Slaat de naam van de chat op waartoe het bericht behoort.<br>
**sender:**Slaat de gebruikersnaam op van de afzender van het bericht.<br>
**content:** Slaat de inhoud van het bericht op.<br>
**read:** Geeft aan of het bericht is gelezen door de ontvanger.<br>


### What does the document structure look like in MongoDB?
**Users:**<br>
> {<br>
>   "_id": "646d2f513ae189c418eea87c",<br>
>   "username": "Deniz",<br>
>   "password": "b0$vwMQ2EBJdBZqeSDG80Gl1ufQxDsnnjJXVNBqrXSMlRzABVqjvIUx6"<br>
> }<br>

**Messages (text):** <br>
> _id: ObjectId('6476a6a80b539793350e9dee') <br>
> content: "Καλά, ευχαριστώ	" <br>
> isGif: false <br>
> chatName: "Greek" <br>
> sender: "Nina" <br>
> timestamp: 1685497512340 <br>
> read: false <br>

**Messages (gif):** <br>
> _id: ObjectId('6476a6660b539793350e9deb') <br>
> content: "https://media4.giphy.com/media/lN8uGegLtwtjFUGI7F/200w.gif?cid=64c2b28…" <br>
> isGif: true <br>
> chatName: "Greek" <br>
> sender: "Deniz" <br>
> timestamp: 1685497446984 <br>
> read: true <br>


### Did you use multiple collections?
Ja, users en messages.
