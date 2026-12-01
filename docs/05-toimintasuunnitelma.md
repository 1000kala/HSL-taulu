# Toimintasuunnitelma

## Osallistujat ja kunkin osuus
Joona Björkroth, itsenäinen työ

## Palautteen analyysi ja kehityskohteiden tärkeysjärjestys
1. Palaute https://moodle.metropolia.fi/mod/forum/discuss.php?d=238004&parent=549889
   - Idea käyttöliittymässä vaihdettavista suosikkipysäkeistä on kieltämättä hyvä, mutta taulun idea oli minulle itselleni näyttää nimenomaan jatkuvasti niitä tärkeimpiä lähtöjä. Tietenkin tilanteet ja tarpeet voivat muuttua, joten kyseinen ominaisuus voisi pitää useampia linjoja "pankissa", vaikka ne eivät olisi juuri sillä hetkellä näkyvillä tai tarpeellisia.

2. Palaute https://moodle.metropolia.fi/mod/forum/discuss.php?d=238004&parent=549902
   - Kieltämättä ongelmakohtien ja rajoituksien läpikäynti jäi esittelyvideolla olemattomaksi. Palautteen antajan kehitysidean ymmärrän samankaltaisena kuin 1. palautteen antajan.

3. Palaute https://moodle.metropolia.fi/mod/forum/discuss.php?d=238004&parent=550200
   - API-rajapinnan ongelmia tai toimivuutta ei tosiaan tullut testattua tai simuloitua, sen takia videolla ei niitä näkynyt. Se oli omaa lyhytnäköisyyttä. Kehitysidea on samantyylinen kuin aiemmilla palautteen antajilla, toki konkreettisen esimerkkitilanteen kera.

4. Palaute https://moodle.metropolia.fi/mod/forum/discuss.php?d=238004&parent=552474
   - Tekemäni rajoitus vain minulle tärkeiden linjojen näkymisestä käyttöliittymässä oli tarkoituksellinen. Minun henkilökohtainen jatkokehitysidea on saada taulu erilliselle näytölle seinälle näyttämään minulle tärkeitä linjoja. Toki tulevaisuudessa saattaa tulla tilanteita, jossa tarvitsenkin toisia linjoja arkipäiväisesti enemmän. Palautteen antajan jatkokehitysidea samaan suuntaan lähtevistä linjoista on hyvä, ja on toteutettukin, koska käyttöliittymässä näkyy metrojen M1 ja M2 lähdöt ja ne menevät samaan suuntaan. Esimerkiksi raitiovaunulinjan 6 ajan aina päätepysäkille asti, joten toinen linja samaan suuntaan ei "auta" siinä. Tietenkään tämä eivätkä muut jäämispysäkkini tullut ilmi esittelyvideossa.

## Toimenpiteet

| Havainto ja merkitys | Toimenpide ja järjestys | Vastuu ja työmäärä | Onnistumiskriteeri ja tarkistustapa |
|---|---|---|---|
| "Linjapankki", Useampi vaihtoehtoinen linja, joita voi vaihtaa käyttöliittymästä | Luoda käyttöliittymään valikko, josta voi valita näkymään halutut linjat | 2h | Käyttöliittymässä on onnistut valikko useammalla linjalla |
| API-rajapinnan testaus, mitä tapahtuu kun on ongelmia rajapinnan datan kanssa | Demota ongelma rajapinan kanssa | 1-3h | Saada vääristynyttä tai ei mitään dataa rajapinnasta |
