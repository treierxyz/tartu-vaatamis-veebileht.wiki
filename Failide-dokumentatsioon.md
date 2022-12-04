Kõikidel lehtedel kasutatavad pildid on eraldi "img" kaustas, kust lehtede HTML'id need otse nime järgi välja otsivad. Scripti tartu-custom-elements.js kaudu, kasutades HTML snippeteid ja CSS faile, tekitatakse igale lehele ühtne stiliseeritud päis ja jalus. On ka lehtedeülene CSS style.css, mis tegeleb lehtede sisu õige küljendamise ja stiilimisega.

## Failipuu
```
.
├── colors.css - sisaldab värvide muutujaid mille abil on lihtsam muuta värve tagantjärele
├── img - kaust, mis sisaldab lehtedel kasutatud pilte
│   ├── ahhaa.png (Allikas: https://www.tripadvisor.com/Attraction_Review-g274959-d2665479-Reviews-Science_Centre_AHHAA-Tartu_Tartu_County.html)
│   ├── Atso_logo.jpg (Allikas: https://www.youtube.com/channel/UC24-wvdnWnRhWGKyDkwTXTw)
│   ├── AURA.jpg (Allikas:https://static-img.aripaev.ee/?type=preview&uuid=d8367fb6-b0cf-5fbb-8568-503b2618df81&width=1200&q=85)
│   ├── Barlova.jpg (Allikas: https://static.visitestonia.com/images/3540795/1600_900_false_false_c276e7734cb041d727b4ad5c2ffa4427.jpg)
│   ├── escape_uus.jpg (Allikas: https://dynamic-media-cdn.tripadvisor.com/media/photo-o/0e/ee/ce/c0/people-trying-to-escape.jpg?w=500&h=-1&s=1)
│   ├── genn.jpg (Allikas: https://tartu.postimees.ee/6400320/genialistide-klubil-algas-murdeiga)
│   ├── Kivi_baar.jpg (Allikas: https://visittartu.com/et/kivi-baar)
│   ├── pealeht_1.png (Allikas: https://et.wikipedia.org/wiki/Fail:T2024.jpg)
│   ├── pealeht_2.png (Allikas: https://uudis.net/627139)
│   ├── Tartu.jpg 
│   ├── tartuseikluspark.jpg (Allikas: https://www.familywithkids.com/ru/estonia/catalog/tartu-seikluspark-verevochnyy-park-priklyucheniy-v-tartu)
│   └── Tartu_vapp_color.svg - favicon (Allikas: https://cvi.tartu.ee/logo-vapp-ja-lipp/)
├── index.html - koduleht
├── päev.html - päeva leht
├── README.md - lühike kirjeldus projektist
├── style.css - peamine CSS stiilileht
├── tartu-custom-elements.js - defineerib kohandatud elemendid
├── tartu-footer.css - jaluse CSS stiilileht
├── tartu-footer.html - jaluse markup
├── tartu-header.css - päise CSS stiilileht
├── tartu-header.html - päise markup
├── õhtu.css - eraldi CSS õhtu lehe tumeda stiili jaoks
└── õhtu.html - õhtu leht
```