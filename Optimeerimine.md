Google PageSpeed hinnangud enne optimeerimise alustamist:
* Home : Mobile – 51, Desktop – 68
* Kandidaadid: Mobile – 54, Desktop – 68
* Tulemused: Mobile – 60, Desktop – 74
* Login: Mobile – 59, Desktop 72

Soovitatud lahendused optimeerimiseks:
Enable Compression
Eliminate render-blocking JS and CSS in above-the-fold content
Leverage Browser Caching
Minify HTML, JS, CSS
Prioritize visible content

### Enable compression

Kliendile saadetavate andmete kokku surumine enne saatmist vähendab  lehe laadimisaega, kuna serveri poolt saadetav andmemaht on väiksem. 
Kokkusurumise teostasime .htaccess faili kaudu, kasutades Apache mod_deflate moodulit, et suruda kokku kõik .js, .css, .html ja .php laienditega failid.

`<ifModule mod_deflate.c>`  
  `<filesMatch ".(css|js|x?html?|php)$">`  
    `SetOutputFilter DEFLATE`  
  `</filesMatch>`  
`</ifModule>`  

Kokkusurumise tulemusel kadus ka vajadus .html, .css ja .js failide minify-mise järele, kuna saadav kasu sellest oleks vaid mõni üksik kB.

Selle lahenduse tulemusel paranesid hinnangud järgmiselt:
* Home: Mobile +7, Desktop +13
* Kandidaadid: Mobile +16, Desktop +19
* Tulemused: Mobile +10, Desktop +12
* Login: Mobile +10, Desktop +15

### Leverage browser caching

HTTP päisesse lisatakse, kui kaua staatilisi ressursse mälus meeles hoida. Tänu sellele ei pea klient serverilt neid ressursse iga kord uuesti alla laadima.
.htaccess failis tehtud muudatused:

`<ifModule mod_expires.c>`  
  `ExpiresActive On`  
  `ExpiresDefault "access plus 1 seconds"`  
  `ExpiresByType image/x-icon "access plus 2592000 seconds"`  
  `ExpiresByType image/jpeg "access plus 2592000 seconds"`  
  `ExpiresByType image/png "access plus 2592000 seconds"`  
  `ExpiresByType image/gif "access plus 2592000 seconds"`  
  `ExpiresByType application/x-shockwave-flash "access plus 2592000 seconds"`  
  `ExpiresByType text/css "access plus 604800 seconds"`  
  `ExpiresByType text/javascript "access plus 216000 seconds"`  
  `ExpiresByType application/javascript "access plus 216000 seconds"`  
  `ExpiresByType application/x-javascript "access plus 216000 seconds"`  
  `ExpiresByType text/html "access plus 600 seconds"`  
  `ExpiresByType application/xhtml+xml "access plus 600 seconds"`  
`</ifModule>`  
  
`<ifModule mod_headers.c>`  
  `<filesMatch ".(ico|jpe?g|png|gif|swf)$">`  
    `Header set Cache-Control "max-age=2592000, public"`  
  `</filesMatch>`  
  `<filesMatch ".(css)$">`  
    `Header set Cache-Control "max-age=604800, public"`  
  `</filesMatch>`  
  `<filesMatch ".(js)$">`  
    `Header set Cache-Control "max-age=604800, private"`  
  `</filesMatch>`  
  `<filesMatch ".(x?html?)$">`  
    `Header set Cache-Control "max-age=600, private, must-revalidate"`  
  `</filesMatch>`  
`</ifModule>`  
 
`<ifModule mod_headers.c>`  
  `Header unset ETag`  
`</ifModule>`  
`FileETag None`  
   
`<ifModule mod_headers.c>`  
  `Header unset Last-Modified`  
`</ifModule>`  


Selle lahenduse tulemusel paranesid hinnangud järgmiselt:
* Home: Mobile +7, Desktop +6
* Kandidaadid: Mobile +1, Desktop +2
* Tulemused: Mobile +1,  Desktop +2
* Login: Mobile +2, Desktop +2

### Eliminate render-blocking Javascript in above-the-fold content

Javascripti failid laaditakse tagataustal, lubades lehe sisu näidata ilma nendeta, säästes lehe laadimisaega.
Selle teostamiseks lisasime scriptide tagidele defer atribuudi, et scriptid laetaks siiski õiges järjekorras (st. jQuery esimesena).
Selle lahenduse tulemusel paranesid hinnangud järgmiselt:
* Home: Mobile +0, Desktop +0
* Kandidaadid: Mobile +4, Desktop +2
* Tulemused: Mobile +4, Desktop +2
* Login: Mobile +4, Desktop +2




Lõpuks:
* Home: Mobile – 64, Desktop 89
* Kandidaadid: Mobile – 75, Desktop 91
* Tulemused: Mobile – 75, Desktop 90
* Login: Mobile – 75, Desktop 91