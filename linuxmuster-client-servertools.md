## linuxmuster-client
* lädt einen Linuxclient herunter.

Die DAten auf dem Server bei linuxmuster.net sollten so sein:

https://download.linuxmuster.net/client-cloops/v7/hwclass/hwclass-clpkg.tar
https://download.linuxmuster.net/client-cloops/v7/hwclass/hwclass-clpkg.meta

In der Datei "meta" steht noch eine Information über das Paket (z.B. welches Linux darin ist, etc.) ebenso wie ein md5 hash-summe über das tar-archiv.

### list-available
zeigt die möglichen Pakete auf dem Server an.
### auto
Die Daten werden heruntergeladen, das Archiv geprüft, entpackt, die notwendigen Daten kopiert und am schluss konfiguiert.



## linuxmuster-mcpfd
(linuxmuster-make-client-package-for-download)

* Erstellt ein Paket für den upload auf den Download-server bei linuxmuster.net
