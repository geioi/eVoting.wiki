Testide sooritamiseks kasutatud programm oli Apache JMeter.

Testimiseks loodi 20 User Agent'i, mis hakkasid saatma päringuid kõikidele alamlehekülgedele.  
Sample'id on 1000 tükki, ehk 20 kasutajat tegi 50 korda päringuid etteantud lehekülgedele. Kõik saadetud päringud said ka vastuse ning vigu ei tekkinud kuskil. Selle tagamiseks sai piiratud päringute arvu minutis 120 peale, et lehte mitte üle koormata. Seega sai iga User Agent keskmiselt saata 6 päringut ühe minuti jooksul.

### Response Time Graph

[Täissuuruses pilt](https://cloud.githubusercontent.com/assets/16280237/25781341/a7734eac-3341-11e7-80a6-437e7d191670.png)
![javaw_2017-05-07_16-00-18](https://cloud.githubusercontent.com/assets/16280237/25781341/a7734eac-3341-11e7-80a6-437e7d191670.png)

Ajavahemiku intervalliks on seatud 3 ja pool minutit (210 sekundit), et punktid poleks omavahel liiga lähestikku koos. Graafilt on näha, et päringute vastuste ajad on enamjaolt ühtlased.  

Lehekülje Tulemused erinevus päringu aja suhtes teistega võrreldes võib olla tingitud sellest, et see leht toetub peaaegu täielikult javascriptile ning peale esimest korda lehe laadimist talletab mingi osa informatsioonist kliendipoolselt (selgitab ka märgatavat response time langust peale esimest päringut). Sellega kaasneb aga probleem, et leht võib talletada vana informatsiooni, uuendamata seda, kui peaks juurde lisanduma uus kandidaat. Selle lahendamiseks peaks tegema lehele force refresh.  

### Summary Report

[Täissuuruses pilt](https://cloud.githubusercontent.com/assets/16280237/25781342/a78cfc6c-3341-11e7-92e7-ef65cfff5f00.png)

![javaw_2017-05-07_16-02-13](https://cloud.githubusercontent.com/assets/16280237/25781342/a78cfc6c-3341-11e7-92e7-ef65cfff5f00.png)  

Lehtede keskmine Response Time on 576 ms, mis pole üldsegi kohutav, sest leht laetakse üpris ruttu ja märkamatult ära, ilma, et segaks kellegi workflow'd. Siiski oleme kindlad, et hea tahtmise korral on võimalik seda numbrit mingil määral veelgi väiksemaks saada.  
  
