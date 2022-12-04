Kõikidel lehtedel kasutatavad pildid on eraldi "img" kaustas, kust lehtede HTML'id need otse nime järgi välja otsivad. Scripti tartu-custom-elements.js kaudu, kasutades HTML snippeteid ja CSS faile, tekitatakse igale lehele ühtne stiliseeritud päis ja jalus. On ka lehtedeülene CSS style.css, mis tegeleb lehtede sisu õige küljendamise ja stiilimisega.

## Failipuu
```
.
├── colors.css - sisaldab värvide muutujaid mille abil on lihtsam muuta värve tagantjärele
├── img - kaust, mis sisaldab lehtedel kasutatud pilte
│   ├── ahhaa.png
│   ├── Atso_logo.jpg (Allikas: https://www.youtube.com/channel/UC24-wvdnWnRhWGKyDkwTXTw)
│   ├── AURA.jpg
│   ├── Barlova.jpg (Allikas: https://static.visitestonia.com/images/3540795/1600_900_false_false_c276e7734cb041d727b4ad5c2ffa4427.jpg)
│   ├── escape_uus.jpg
│   ├── genn.jpg (Allikas: https://tartu.postimees.ee/6400320/genialistide-klubil-algas-murdeiga)
│   ├── Kivi_baar.jpg (Allikas: https://visittartu.com/et/kivi-baar)
│   ├── pealeht_1.png (Allikas: https://et.wikipedia.org/wiki/Fail:T2024.jpg)
│   ├── pealeht_2.png (Allikas: https://uudis.net/627139)
│   ├── Tartu.jpg
│   ├── tartuseikluspark.jpg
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