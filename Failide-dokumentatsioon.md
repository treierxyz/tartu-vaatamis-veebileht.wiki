Kõikidel lehtedel kasutatavad pildid on eraldi "img" kaustas, kust lehtede HTML'id need otse nime järgi välja otsivad. Scripti tartu-header.js ja selle sisese tartu-header.css kaudu, kasutades HTML snippetit tartu-header.html ja värvide faili colors.css, tekitatakse igale lehele ühtne stiliseeritud päis. On ka lehtedeülene CSS style.css, mis tegeleb flexboxiga lehtede sisu õige küljendamisega.

Lisaks on igal lehel kolmest oma HTML fail(index.html, päev.html ja õhtu.html) ja CSS fail (index.css, päev.css ja õhtu.css). HTML-failides kutsutakse välja vajalikud CSS-failid ja script tartu-header.js. 

