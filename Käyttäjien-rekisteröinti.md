Tavoite on tarjota automatisoitu rekisteröinti-flow uusille käyttäjille. Ylläpidolle mahdollisuus seurata ylläpidon matrix-kanavalta uudet registeröinnit.


## Speksi käyttäjän flowlle

1. Käyttäjä avaa rekisteröintiä varten tehdyn verkkosivun
2. Käyttäjä syöttää oma tiedot
  - Sähköpostiosoite
  - Käyttöehtojen hyväksyntä

3. Submit form
4. ???

## Avoimet ongelmat?

- Jos sähköpostitse jaetaan token, niin miten varmistutaan siitä, että synapse-käyttäjä luodaan samalla sähköpostiosoitteella?
- Vaihtoehtona on luoda käyttäjätunnus suoraan synapselle formin toimesta, mutta tällöin pitää kysyä jo tässä vaiheessa käyttäjän haluama MXID
- Käytetäänkö user-backendinä keycloackia vai jotain suoraan synapsen kantaa?
