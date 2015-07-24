#Yhteiskäyttötesti (Collaborative Testing Session)

![](http://i.dailymail.co.uk/i/pix/2014/04/28/article-0-1D6A431C00000578-979_634x471.jpg)

  * Pidetään 24.7.2015 "Collaborative Testing Session" (eräänlainen Acceptance Testing)
  * Pidämme ohjauskeskustelun 9:15 ja sitten jalkaudutaan koneille...
  * Pyritään siihen, että jokaisella olisi käytössään testin aikana useampi kone kuin vain yksi!   
  * Jokainen testaaja valitsee yhden käyttis + selain yhdistelmän ja keskittyy testaamaan sitä, mutta samalla seuraa muita (jos vain mahdollista)
  * Etsitään tilat ja asemat klo 9:45 mennessä ja aloitetaan heti kun kaikille sopii!
  * Testikohteena (test target) on http://foreman.n4sjamk.org
  * Tarkemmat taulut ilmoitetaan flowdockissa
  
(SUT) Softaversiot: (Muista lisätä Github issueen)

  * Client version	v1.2.100
  * API version	v0.4.38
  * IMG version	v0.1.10
  * IO version v0.2.9

##Tavoite:

  * Päätavoite käyttää mahdollisimman erilaisia ympäristöjä testin aikana (kirjataan ne alla olevaan listaan)
  * Kerätään kaikki huomiot talteen ja sitten kirjoitetaan ne Github Issueiden muotoon! (jokainen huolehtii omansa)
  * Tutkia myös miten performanssi muuttuu kuormituksen myötä

## Hyvä tietää ?

  * tiedossa olevat viat ? [Katso täältä](https://github.com/N4SJAMK/teamboard-client-react/issues)
  * Onko jotain mitä pitää vältää ?
  * Mikä vaatii erityisesti huomiota

## Strategia:

  * Pyritään alussa luomaan yksittäisiin tauluihin liikennettä, testitauluissa ei saa tehdä ominpäin juttuja vaan seurata mitä Flodocissa pyydetään...
  * Omilla tauluilla voi kikkailla enemmän..
  * Kokeillaan Luoda Locust skripteillä hieman pohja liikennettä palveluun..


  








##Miten:
 
  * Eli jakaannutaan eri luokkiin, joista löytyy eri koneita.
  * Ilmoittakaa Flowdockissa, jos oletta valmiina ja missä mahdollisesti toimitte.
  * Tulen tarvittaessa avaamaan ovia (Narsu)  
  * Tiimissä >2 jäsentä, niin ainakin toinen voi kommentoida samaan aikaan (Flowdockissa) jos tilanne sitä vaatii

##Mitä tehdään.

  * Käydään saman tyyppinen sessio läpi, mutta vielä organisoidummin!

##Koordinointi & välineet

  * Kaikki toiminta tapahtuu flowdockin kautta!

##Tulokset


## Testiympäristöt

Eli lähetä minulle tieto FlowDock kanavassa testiympäristöstäsi: Muodossa

Nimi + ( n kpl Käyttis + Selain, n kpl käyttis + selain) 

esim. "MasaMies (1kpl Chrome Ubuntu + 1 kpl OSX Safari)"


  * Jarmo (1 kpl ubuntu 14.04 Firefox 38.0)
  * Taneli OSX Yosemite Version 8.0.5 (10600.5.17)
  * Janne ubuntu 14.04 Firefox 38.0
  * Petri Ubuntu 14.04 Chromium 43.0.2357.130
  * Janne: (1kpl Ubuntu 14.04 Firefox 39.0)
  * Arttu (1 kpl win7 chrome 43, 1kpl win 7 firefox 38.0.5)
  * Jani: (1kpl Ubuntu 14.04 Firefox 40.0)
  * ArttuI: (1kpl win7 Opera 12.17, 1kpl win7 firefox 38.0.5)
  * Heli (1 kpl iPad iOS 8.3 (12F69) Safari)
  * Aatu:(1kpl win7 chrome 43, 1kpl win7 firefox 38.0.5)
  * JanneK: (1kpl Google Chrome 44.0.2403.89 m, 1kpl Mozilla Firefox 38.0.5, 1kpl Internet Ecplorer 11)
  * Narsu (1 Kpl Win 11 IE, 1 kpl Ubuntu 14.04 Chrome, 1 kpl Android Samsung 10.1 + Chrome,  1kpl JAMK Desktop IE 11) 
  * Lasse: (1kpl Windows 7,  Firefox 38.0.5, IE 11)
  * Santtu (2kpl win7 chrome 43 2kpl win7 firefox 38.0.5)
  * Teemu: (Ubuntu 14.04, Chrome 42.0.2311, Ubuntu 14.04 Firefox 39.0, ubuntu 14.04 Opera 30.0)
  * Mikko:(1KPL WIN 8.1 +IE11) 

 

### Näitä käytettiin aiemmin 9.7.2015
 
  * Heli (1 kpl OS X Yosemite Safari Version 8.0.6 (10600.6.3))
  * Matti (1kpl Chrome Ubuntu + OSX Safari)
  * Niko (1kpl Windows Chrome Version 43.0.2357.130 m + Windows Opera 30.0.1835.88)
  * Tommi: (5kpl IE, 5kpl Chrome, 5kpl Firefox, 5kpl Opera)
  * Aatu (1kpl  Chrome Ubuntu + IOS 8.4 Safari)
  * Teemu: (1 kpl Ubuntu 14.04 Chrome 42.0.2311.135 (64-bit) + Firefox 38.0)
  * JanneK (1kpl Chrome Ubuntu + 1kpl Firefox Ubuntu 38.0)
  * Narsu: (1 Kpl Ubuntu 14.04 Firefox 38 + Chrome + 1 kpl  Windows IE 10) 
  * NikoL (6kpl Windows IE 11, 6kpl Windows Chrome 43.0.2357.130, 6kpl Windows Mozilla Firefox 38.0.5, 6kpl Windows Opera 12.17)
  * Petri (Ubuntu 14.04 Chromium 41.0.2272.76 ja Firefox 38.0)
  * Lasse (3kpl Windows IE 11, 3kpl Windows Chrome 43.0.2357.130, 3kpl Windows Mozilla Firefox 38.0.5, 3kpl Windows Opera 12.17)
  * Tommi (6kpl Firefox 38.0.5 + 6kpl Chrome 43.0 + 6kpl IE 11.0 + 5kpl Opera 12.17 + 1kpl Android Chrome 43.0)