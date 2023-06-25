## Integratie Adaptable

Na het afmaken van mijn product was het tijd om de website online te zetten, hiervoor koos ik Adaptable. Dit komt omdat andere providers blijkbaar socket.io niet ondersteunde en aangezien mqtt een soortgelijke functionaliteit is, nam ik aan dat Adaptable dit ook zou kunnen. Verder is Adaptable erg gebruiksvriendelijk en geeft een duidelijke log weer als er iets fout gaat. Uiteraard ging er ook iets fout bij het uploaden van de repo ook al wist ik in mijn hoofd de trucjes voor een succesvolle deployment al na mijn vele fouten tijdens de vorige sprint. Gelukkig geeft Adaptable alle errors tijdens een deployement duidelijk weer, hier kwam ik de volgende error nodig boven alle andere:

 
![image](https://github.com/MokhtarAkle/proof-of-concept/assets/45001009/30de8e6a-8d7b-4b30-a91b-a82a0d5438e5)

Deze error zorgde voor een hele reactie aan errors waardoor de deployement fout ging. Het eerste dat ik deed was de exacte error googlen en hier kwam ik al snel de volgende thread nodig met een handige bron: 

![image](https://github.com/MokhtarAkle/proof-of-concept/assets/45001009/58bf7058-3cab-441a-a247-dfc15c806ab0)

Na dit te lezen heb ik mijn start script aangepast met de --experimental-json-modules flag er tussen zodat adaptable dit las. Hiermee dacht ik dat de problemen waren opgelost maar na het laden van mijn site realiseerde ik me dat de mqtt functionaliteit niet werkte. De console gaf me de volgende error:

![image](https://github.com/MokhtarAkle/proof-of-concept/assets/45001009/30c72d35-00b5-47d6-b3f8-660ea0007ebe)

Na nog een snelle google realiseerde ik me dat ik simpelweg de meegegeven port en adress moest veranderen naar een meer secure protocol namelijk tls. Gelukkig had mijn gebruikte broker ook een encrypted port dus na die beide even snel te veranderen stond de website werkend online.
