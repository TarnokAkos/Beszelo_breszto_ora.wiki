## A beszédhez szükséges modulok telepítése a Raspberry-re
Amint a projektem címéből is kiderül az ébresztő óra beszélni fog ezt valahogy meg kell valósítani. Ehhez használtam a Text To speech (TTS) motor
telepítettem. A modulnak számos beállítási lehetősége van én az egyszerűség kedvéért az Espeak motort használtam. A telepítéshez a terminálban 
_"sudo apt-get install espeak"_ és a _"sudo apt-get install python-espeak"_ parancsokat kell futtatnunk. 

## Grafikus kezelő felület megalkotása

Az óra elkészítésének első lépéseként a jól használható kezelő felület megalkotása volt a cél. A fő cél az volt, hogy olyan felhasználók is
könnyen tudják kezelni az órát akik nem feltétlen rendelkeznek mélyre hatoló informatikai tudással/tapasztalattal. Hiszen hiába tudjuk mi
informatikusok jól használni a terminál felületet ez nem feltétlen igaza egy átlag felhasználóra.

![](https://build-system.fman.io/static/public/img/qt-designer-windows.png)

Ehhez a projekthez egy olyan GUI-t kellet megalkotni amin a felhasználó látja a valós időt és e mellett egyszerűen tudja beállítani magának az 
ébresztőt. Erre rengeteg mód áll rendelkezésére. Ahogy én utána keresetem a legegyszerűbb de sok fejlesztő  által kedvelt, mert meggyorsítja a fejlesztési folyamatokat, ez a program PyQt4. Ennek a programnak több változata is létezik de én a 4-est használtam a GUI megalkotásához.Ezt a Pinkre egy sor alkalmazáával megtudjuk tenni _"sudo apt-get install python-qt4"_ A Designer segítségével egy eszköz tárból gond nélkül tudjuk az általunk kívánt felületet megalkotni. Mentés után egy .ui filet kapunk amit bármikor módosítani tudunk a kedvünk szerint. A későbbiekben ezt exportáltam a Python programba.

![](https://circuitdigest.com/sites/default/files/inlineimages/u/GUI-design-for-Jarvis-themed-Speaking-Alarm-Clock.png)

## A hátralévő rész megalkotása Pythonnal

A kód nagyjából már alapból megvan a QT desinger program által.A kód ezen része tartalmazza a képernyőn megjelenő dolgok fajtáját, stílusát, méretét és pozícióját. Ez után már csak működésre kell bírnunk ezeket az elemeket.

Első lépésben meg kell hívnunk azokat a modulokat amik kellenek az óra működéséhez. Ezek a következők lesznek PyGt4, espeak, strftime

> * form Pyqt4 import QtCore
> * from espeak import espeak
> * from time import strftime 

Ezekből  az első a felhasználói felülethez kell  a második a beszédhez (szövegfelolvasás), az utolsó pedig az idő szinkronizálásához. 
A programban ezt követő rész a GUI kód ahogy azt már korábban is írtam. A kód ezen része tartalmazza a képernyőn megjelenő elemek  tulajdonságait és funkcióit. 

> * self.Time_LCD = QtGui.QLCDNumber(self.centralwidget)
> * self.Time_LCD.setObjectName(_fromUtf8("Time_LCD"))
> * self.Time_LCD.setDigitCount(8)
> * self.Time_LCD.display(strftime("%H"+":"+"%M"+":"+"%S")) 
> * self.gridLayout.addWidget(self.Time_LCD, 1, 0, 1, 3)

Majd a beállítást kezelő gomb jön ami élesíti az ébresztő órát.Amikor a felhasználó megnyomja a gombot akkor kell élesíteni az órát erre a button_pressed metódust használtam.

> * self.pushButton = QtGui.QPushButton(self.centralwidget)
> * self.pushButton.setObjectName(_fromUtf8("pushButton"))
> * self.pushButton.clicked.connect(self.button_pressed)
> * self.gridLayout.addWidget(self.pushButton, 2, 1, 1, 1)
> * MainWindow.setCentralWidget(self.centralwidget) 

Ezt követően el kell tárolnunk azokat az értékeket amiket az eszközt használó beállított. Ezen változók tárolására az **alarm_h** és **alarm_m** változót használjuk.Ezt követően tudjuk a tárolt értékeket össze hasonlítani az aktuális idővel.

> * def button_pressed(self): 
> * print("Button Pressed")
> * alarm_time = str(self.Set_Time.time())
       
> * self.alarm_h = int(alarm_time[19:21]) #value of hour is sotred in index value 19 and 20
> * self.alarm_m = int (alarm_time[23:25]) #value of minute is sotred in index value 23 and 24

> * message = "Alarm is set at " + str(self.alarm_h) + " hours " + str(self.alarm_m) + " minutes"
> * self.label.setText(_translate("MainWindow", message, None)) 
> * espeak.synth (message) 

Nem utolsó sorban kell egy módszer arra, hogy a felhasználó által be állított értékeket össze hasonlítsuk az aktuális idővel, majd ez után értesíteni tudjuk a felhasználót a sikeres élesítésről. Erre a programban a time funkciót használjuk. A funkció össze hasonlítja a current_h-t az alarm_h-val majd ugyan ezt megtesz a perceket tartalmazó váltózókkal is. Ha ezek egyezzenek akkor bekapcsol az óra és a GUI felirat mellett egy hang üzenettel is jelez a felhasználónak. Most amikor az óra  működésbe lép az aktuális idő bemondása mellett jó reggeltet köszön, de ezt át írhatjuk bármien tetszóleges szövegre a message1 váltózó módosításával.

>* def Time(self): #Function to compare current time with set time
>* self.Time_LCD.display(strftime("%H"+":"+"%M"+":"+"%S"))
>* self.current_h = int (strftime("%H"))
>* self.current_m = int (strftime("%M"))

>* if (self.current_h == self.alarm_h) and (self.current_m == self.alarm_m) and ((int(strftime("%S"))%15) == 0): #if the both time match
>* print("ALARM ON!!!!!")
           
>* message1 = " The time is " + str(self.alarm_h) + " : " + str(self.alarm_m) + " on " + strftime("%A")
>* message = "Sir, Good morning.. This is your wake up Alarm." + message1

>* self.label.setText(_translate("MainWindow",message1, None)) #display the message on GUI screen 
>* espeak.synth (message) #speak the message through audio jack
>* time.sleep(1)

## Fontos!
A hardveres és beüzemelés útmutatót rész a használati utasítás című rész tartalmazza. A teljes és működő program kód pedig megtalálható a kód szekció alatt. 