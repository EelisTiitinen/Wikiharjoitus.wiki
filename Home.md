# Wikisivut koodin dokumentointiin
Sivut tehdään Markdown sivunkuvauskielellä. Niiden tietotyypi `.md`. Kieli perustuu erikoismerkkien käyttämiseen tekstin muotoiluun. Tärkeimmät tagit ilmenevät seuraavasta taulukosta:

| Tagi | Käyttötarkoitus | Näppäinyhdistelmä | Suomi | Englanti |
| --- | --- | --- | --- | --- |
`#` | Otsikko | `VAIHTO` + `3` | Risuaita | Hashtag
`*` | Ranskalainen viiva | `VAIHTO` + `'` | Asteriski | Star
`**` | Lihavointi | `VAIHTO` + `'` | | |
`_` | Kursivointi | `VAIHTO` + `-` | Alaviiva | Underline
`>` | Lainaus | `VAIHTO` + `<` | Oikea kulmasulku | Right angle bracket
`:` | Emoji | `VAIHTO` + `.` | Kaksoispiste | Colon
` | Koodi | `VAIHTO` + `´` | Grav | Back tick

Kun tarvitaan pidempi koodilohko se tehdään kirjoittamalla 3 Back tick - merkkiä ja niiden perään ohjelmointikielen nimi. Kun koodilohko päättyy, sen perään tulee taas 3 back tick -merkkiä. Seuraavassa esimerkissä on Python-koodia: 

``` python
pisteet = int(input("Kuinka paljon sait pisteitä? "))
arv = "arvosanasi on: "
if 86 <= pisteet <= 100:
    print(arv + "Kiitettävä")
elif 71 <= pisteet <= 85:
    print("Hyvä")
elif 50 <= pisteet <= 70:
    print(arv + "Tyydyttävä")
elif pisteet < 50:
    print(arv + "Hylätty")
```
