##  A használathoz szükséges eszközök:
* 1 db Raspberry Pi 3-as vagy 4-es
* 1 db hangszóró és egy hozzá tartozó aux kábel, vagy  egy bluetooth hag eszköz
* 1 db monitor vagy 1 db a másik csatlakozókat használó kijelző amit csatlakoztatni tudunk a Raspberry-re
* Egy billentyűzet és egér párosa a program indításához és az ébresztő be állításához
* Aktív internet kapcsolat ami az idő szinkronizációhoz kell 
* 1 db micro HDMI-t sima HDMI-re átalakító

## Beüzemelés: 

1. Python 2 shell használatával
Miután bekapcsoltunk a Raspberry-t a menü programozás füle alatt a python2 shell ezt elindítjuk.
A következő lépésben a File fül re kattintva meg nyitjuk az "ora.py" nevü filet majd futtatjuk( Run -> Run module )
Ezek után ha mindent jól csináltunk be kell töltődnie a kezelő felületnek.
2. Terminálon keresztüli indítás
Első lépésként nyissuk meg a terminált majd gépeljük be a következőt: _"python2 ora.py"_. Ennek a rövid sornak a begépelés után 
hasonló módon el indul a felhasználói ablak.

## Hardverek előkészítése:
Előkészítés ként készítsük elő az utasítás elején felsorolt eszközöket. Fontos, hogy ha nem áll rendelkezésünkre olyan kijelző ami micro HDMI csatlakozóval rendelkezik, akkor minden kép szükségez legalább egy de vélhetően két fajta át alakító a működéshez.

Abban az esetben ha egy 3.5 inch-es kijelzővel szeretnénk ahhoz használhatunk GPIO-ra vagy a dedikált display csatlakozóra kapcsolható eszközt is. Ezen kijelzők beüzemelése annyiban komplikáltabb csak, hogy a hozzájuk tartozó illesztő programot kell a terminálon keresztül telepítenünk, ezek leírása mellékelve van az adott periféiához. Ezek a piacon kapható különböző mérető kijelzők abban tudnak nagy segítségünkre lenni, hogy ezek által mobilizálni tudjuk a Raspberrynket.  