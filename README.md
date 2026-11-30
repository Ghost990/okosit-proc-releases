# okosit-proc kiadások

Itt csak a Windows telepítők és az automatikus frissítés fájljai vannak. A forráskód privát.

**Telepítés:** a [Releases](https://github.com/Ghost990/okosit-proc-releases/releases/latest) oldalon töltsd le az `okosit-proc-Setup-<verzió>.exe` fájlt, és futtasd. Rendszergazdai jog nem kell.
Az első indításkor a Windows "Ismeretlen kiadó" figyelmeztetést mutathat: *További információ → Futtatás mindenképp*.

**Frissítés:** magától történik. Az app a háttérben letölti az új verziót, ellenőrzi az aláírását, és bezáráskor feltelepíti.

Minden telepítő mellett van egy `.sig` fájl: ez az Ed25519-aláírás, amit az app a beépített kulccsal ellenőriz, mielőtt bármit telepítene.
