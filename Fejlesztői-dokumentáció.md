# Fejlesztői dokumentáció

## Alapötlet


### Az alapötletünk az volt hogy létrehozunk egy olyan okostükröt, amelynek legfontosabb funkciója biztonsági. Egy tükörkeretbe bevan építve egy kamera, amely folyamatosan figyel és maga a program mozgás hatására elindul, és azokat a személyeket akiknek nem kellene tartózkodnia a tükör előtt egy üzenet segítségével eljuttatjuk magunkhoz csatolt képpel és üzenet elküldésével egy email formájában. Ezen felül hogyha mi felakarjuk oldani a tükröt feltudjuk, akkor élvezhetjük az okostükör funkcióit.


## Hardveres elemek:

## Raspberry Pi 3
<br />

  ### **Mi a Raspberry Pi 3 Model B-t** választottuk, nem a legjobb vagy a leggyorsabb, de a program lefuttatásához elegendő és megfelelő. Ha van módunk és pénzünk rá akkor ajánlott újabb verziójú raspberry Pi-t vásárolni, amely a program futásán is megfog látszani, mivel a mesterséges intelligencia sok energiát igényel. Ezt a terméket akár innen is betudjuk szerezni: https://www.alza.hu/raspberry-pi-3-model-b-d4078690.htm
<img src="https://www.hestore.hu/images/comp/full/M2lyYnAz.jpg" width="400" height="300" />

<br />

## Webkamera

  ### A következő hardveres elem, az pedig egy webkamera használata, mi egy egyszerűbb, régi webkamerát használtunk fel erre a feladatra, melynek a pontos neve: Trust Spotlight Pro, Videófelbontása 1280 x 1024, USB csatlakozóval rendelkezik, 3 megapixeles, és beépített mikrofon is található benne. Maximum 30 fps-ben tud felvételt készíteni. Itt is fontos megjegyezni, hogy minél jobb kamerát használunk, annál jobban fog működni a program. Főleg a mesterséges intelligenciához elengedhetetlen egy jó minőségű kamera, hogy a felismerendő személyt, mindenképpen fel tudja könnyen, és gyorsan ismerni.
<img src="https://d7qztf2ityad6.cloudfront.net/16428/16428_pictures_product_visual_1.png?f=RM1920,800" width="300" height="300"/>
<br />

## Monitor
<br />

  ### Az utolsó hardver elemünk, pedig egy monitor. Pontosabban megnevezve mi a BenQ FP73G-t használtunk erre a feladatra.1280x1024 a felbontása, VGA kábellel tudjuk csatlakoztatni a számítógéphez, viszont hogyha a Raspberry PI 3 B hez szeretnénk csatlakoztatni, akkor szükségünk van egy VGA ból HDMI alakítóra amelyről egy képet is fogok csatolni, hogy hogyan is kell kinéznie. Ez már egy kimondottan elavult monitornak számít, itt is fontos megjegyezni, hogy minél jobb felbontású monditort használunk, az okostükör funkció része annál jobban fog látszódni.
<br />

<img src="https://s13emagst.akamaized.net/products/612/611663/images/res_5d46c3c790f99b1b8d56112e1b3e452a.jpg?width=450&height=450&hash=09782CAFC8CB30180665D2FD8EC9F9F2" width="300" height="300" align="right"/>

<img src="https://hardwaredepo.hu/files/benq_fp73g_17_col_hasznalt_tft_monitor.jpg" width="300" height="300" />

<br />

## Operációs rendszer:
<br />

  ### Operációs rendszer a legelső feladat amelyet kikell tudnunk választani. Többfélével is próbálkoztunk elöszőr, kipróbáltunk 64 bit-es verziót is, viszont azzal előjött az a probléma, hogy a modulok telepítése közben sajnos nem elfogyott a RAM. Ennek következtében miután Google segítségével megtaláltuk a hibakódot akkor jöttünk rá ,hogy azt a fajta hibakódot azért adta ki, mert elfogyott a RAM. Ezt követően 32 bites verziókat próbáltunk ki. [Innen](https://www.raspberrypi.com/software/) tudjuk letölteni a Raspberry Pi operációs rendszert. Szükségünk lesz egy SD kártyára is minimum 16Gb-osra hogy legyen rajta bőven hely, de ha tudunk akkor akár mégnagyobb kapacitással rendelkező kártyát vásároljunk meg és használjunk, főleg akkor, hogyha az adatbázisban sok képet szeretnénk eltárolni. Nem szabad elfeledkezni arról sem, hogyha esetleg valami már eleve lenne az adott SD kártyán akkor azt előtte töröljük le, mert ez a Rasbian telepítő picit átformázhatja az SD kártyánkat és akár fájlok is elveszhetnek róla, ezen felül maga Rasbian lehet hogy pont emiatt nem fog működni megfelelően.
<br />

## Programozási nyelv

<br />

  ### Az alapvető és egyetlen programozási nyelv,amelyet érdemes tudni az a Python. Python alapú ez a program, rengeteg különböző modulok vannak importálva amelyekre szükség van a program lefuttatásához. Ezeket a modulokat lejjebb részletesen leírtuk hogy hogy lehet megtenni, de összességében ez az egész projekt csak a Python nyelvet használja. Pythonból is minimum a 3.7 es verziót kell letöltenünk hogy mindenképpen jó verziójú modulokat tudjunk importálni a programunkhoz és hogy lehetőleg minden kompatibilis legyen mindennel. a Python telepítéséről és a Python verziójának megnézéséhez tartozó parancsokat, lejjebb részletesebben leírtuk. Ha nem sikerülne azokkal megoldani, akkor [Innen](https://www.python.org/downloads/release/python-370/) letudjuk tölteni a megfelelő verziót. A programozáshoz a Pycharm nevezetű IDE-t tudjuk ajánlani, valamint ennek az IDE-nek van bal alul egy olyan gombja hogy terminál, annak segítségével is fel tudjuk telepíteni a szükséges modulokat, hogyha más módon nem sikerülne.

  ### Egy darab programfile van, tehát egybe van az egész, nem szedtük szét több kisebb részletre,azonban hogyha Pycharm IDE-t használunk akár a program lefuttatásához is, akkor hamar rájöhetünk a különböző hibákra amik előfordulhatnak. A programban több eljárás és függvény is van amely mégis átláthatóbbá teszi.
<br />

## A programhoz hozzátartozik 2 féle API használata is
<br />

  ### A newsapihoz tartozó url itt található https://newsapi.org/ Ahogy rámentünk az oldalra rákell kattintanunk a 'Get APi Key' gombra ezt követően kitöltjük ez azt oldal-t ami betöltött, megadjuk mi legyen a fiókunk neve megadjuk azt is,hogy mi az email címünk mi legyen a jelszó, és elfogadjuk a feltételeket Ezt követően fogunk kapni egy email-t amit ha belépünk az email fiókunkba és visszaigazoljuk akkor meg is lesz a saját API-keyünk. Ezt az API-t arra használjuk fel a programban, hogy híreket tudjunk kapni, arról az országról amelyet éppen beállítunk. És azt az API key-t kell odatenni amit a felhasználói útmutató mondd pl 15. pontjában
<br />

## Az időjárás (weather API) -hoz tartozó fiókot itt tudunk létrehozni:

<br />

### [EZ a link](https://home.openweathermap.org/users/sign_up)

  ### Azt kitöltjük majd a létrehozott fiókhoz emailben ha visszaigazoljuk autómatikusan fogunk kapni majd egy API key-t amit oda kell megadnunk amit a felhasználói dokumentáció ír le a 16. pontjában. Ezen az oldalon kitudjuk választani, hogy számunkra melyik a megfelelő csomag. Van az ingyenes én ezt javasolnám, ez is bőven elég egy egyszerű ember számára. Ettől az API-tól hogyha kiválaszottuk az ingyenes verziót akkor sokféle információt kapunk meg. Megkapunk egy adott helyhez tartozó időjárást, azt is hogy hány fok van ott, mekkora a páratartalom, milyen idő várható előreláthatólag, betudjuk állítani a hőmérséklet méréshez tartozó mértéket, amely lehet Celsius fok vagy Fahrenheit.
<br />

# Programkód

<br />

##  1. Rész

<br />

  ### A programunk alap logikáját fogom részletesebben ide leírni elöszőr, majd pedig megpróbálom egy algoritmus ábrával szemléltetni hogy hogyan is működik egészben a rendszer és hogy milyen logika is van mögötte. Tulajdonképpen a webkameránk által elöszőr is csinálunk egy képet a program segítségével ezt a képet amely jpeg formátumú elmentjük egy helyre ahol utána a program később továbbra is feltudja használni majd pedig ennek a jpeg formátumú képnek kikérjük a pixelszámát amelyet egy változóba el is mentünk, ezt követően belemegyünk egy végtelen while ciklusba amelyben létrehozunk ciklusonként egy új képet (mely képes magát felülírni a következő körben, annak érdekében hogy ne telljen meg a mappa feleslegesen túl sok képpel) ez is jpeg formátumú kép és ennek is elmentjük a pixelszámát , ugyanezen cikluson belül ezt követően összehasonlítjuk az előbb említett 2 változó pixelszámát hogyha 13 ezer pixel különbség van a kettő változó között, akkor több mint valószínű, hogy mozgás történt, a kamera ugye egy irányba néz bekértük a képet és mivel beindúlt a program és a végtelen ciklus ezért egészen addig bentmarad a végtelen ciklusban, ameddig mozgás nem történik. A 13 ezer az egy absztrakt szám amit többszöri kísérletezés után fedeztünk fel mint kimondottan megbízható szám. Fontos megemlíteni, hogy ezt a pixelszámot lehetséges hogy átkell állítanunk akkor hogyha másfajta kamerát használunk mert ez a mi webkameránkkal kimondottan jól müködött viszont ha nagyobb vagy kisebb felbontású képeket gyártunk a webkameránkkal, akkor előjöhet az a probléma hogy ezen a pixelszámon változtatnunk kell annak érdekében, hogy hatékonyan müködjön a mozgás érzékelés. Ennek a fajta megoldásnak az az előnye, hogy nincs szükségünk külön mozgásérzékelőkre amikre utána reagál a program, hanem elég egy webkamera hozzá amit később is feltudunk használni más funkcióra is. Költségtakarékos megoldás, persze a hatékonyság az nem 100%-os ezért ha biztosra akarunk menni, akkor valamilyen más fajta megoldást keresünk a mozgásérzékelésre és azt építjük bele a programba.
 
<br />

##  2. Rész

<br />

  ### Miután mozgást érzékelt a program ezt követően eltávolítjuk a mappánkból azt a 2 képet amelyet a webkameránkkal generáltunk, mert már nincs rájuk szükség, valamint így nem marad nyomuk. Ezt követően egy try-except blokk felhasználásával a try blokkon belül megpróbáljuk kikérni az sqlite-os Image_data.db fájl-ból az első adatot. Hogyha nincs létrehozva még maga ez az adatbázis ,akkor a program átugrik az except részhez, mert ugye hibát fedezett fel a try blokkon belül és ezután az except résznél létrehozzuk magát az adatbázist és el is tároljuk egy változóba azt a képet,arról a személyről, aki majd feltudja oldani a tükröt. Ahhoz hogy eltudjuk tárolni magát a képet előtte átkell alakítanunk byte-os formátumra, amelyre létrehoztunk külön eljárásokat és függvényeket amelyek megteszik ezt nekünk, konkrétan az insert nevü eljárásnak kell megadnunk a képnek az elérési útját és az automatikusan át is alakítja és el is tárolja a képet a megfelelő formátumban. Mivel eltároltuk a képet az adatbázisban ezért a képet kitöröljük a mappából. ezt követően kivesszük az adatbázisból a képet létrehozzuk a mappánkban újra amit úgy tudunk megtenni, hogy a (b) változóba elmentjük a kép adatait byte-os formában és utána ezt vissza tudjuk alakítani a mappánkban normál jpeg képpé.Ezt követően ennek a személynek a képét belevezetjük a mesterséges intelligencia modul használatával egy változóba, ahol a mesterséges intelligencia elmenti a képen szereplő személy arcának az aspektusait.Ezután kitöröljük a képet a mappából a képet, majd pedig a felhasználói dokumentáció szerint leírtaknak megfelelően beírjuk a megfelelő helyekre az adatokat a newsapi-ba és a weather api-ba. Ezeknek az a szerepe hogy az okostükrön megtudjunk jeleníteni időjárás és hír adatokat.

<br />

## 3. Rész

<br />

   ### Ezt követ egy újabb ciklus, amely 20 szor fut le maximum. Ez egy olyan ciklus amelyben létrehozunk egy képet a webkameránk által azt a képet elmentjük a mappánkba majd pedig a mesterséges intelligencia modul segítségével, összehasonlítjuk az újonnan létrehozott képen szereplő arc aspektusokat ,annak a személynek az arc aspektusaival, akinek a képét az adatbázisunkban elmentettük. Nyílvánvalóan hogyha egy személy csak elhaladt a kamera előtt akkor az általunk létrehozott képen arc sem fog szerepelni ezért egyből negatív egyezést fog mutatni a mesterséges intelligencia. Abban a pillanatban , amikor összehasonlítás közben, a mesterséges intelligencia felismeri az arc tulajdonságok megegyezését kilép ebből a ciklusból. Viszont hogyha 20 kör alatt egyszer sem ismeri fel az arcot, akkor átlépünk egy másik helyre, ahol automatikusan emailt küldünk erről a próbálkozni kívánt személyről. Ami pontosan azt jelenti hogy az utolsó kép inputot hozzácsatoljuk egy emailhez valamint egy üzenetet is hogy valaki járt a házban, ezen felül még a pontos időt is. Ezt követően ezt az email-t elküldjük az általunk megadott helyre. Ha viszont felsimerte a megegyezést a mesterséges intelligencia, abban az esetben feloldódik az okostükör, ahol látni fogjuk a pontos időt, az időjárást, a páratartalmat, és a legfrissebb híreket is.

## 4. Rész

  ### A Tkinter modul segítségével hoztuk létre az okostükör felületét és annak megjelenítését. Bekérjük a változókba a képernyő felbontását, ami azt jelenti hogy a szélességét is és a hosszúságát is. Többféle eljárást is használunk a pontos idő megjelenítésére, annak érdekében hogy folyamatosan frissítve  a megfelelő időt tudjuk megjeleníteni a tükrünkön. Mi saját magunk számára beálítottunk a news API-nál hogy 70 karakternél hosszabb híreket ne jelenítsünk meg ,mert a kis felbontású monitor képernyőjén nem férne ki és hogyha több sorba törnénk meg akkor már nem lenne annyira esztétikus, ebből fakadóan a 70 karakteres limitben döntöttünk. Természetesen más felbontású képernyőn ezt személyre lehet szabni hogy melyik megfelelő és mekkora karakternagysággal néz ki a legjobban a hírek címeinek a megjelenítése. Ugyanez a tanács vonatkozik az időjárás kiírásnál és a pontos idő kiírására is. A képernyő háttérszínét a karakter színét és a szöveg nagyságát mindent saját kedvünk szerint áttudjuk állítani, ezzel érdemes kísérletezni és próbálgatni hogy milyen felbontáshoz milyen arányok a legmegfelelőbbek. 

<br />


## Programkódhoz tartozó ábra

<br />

<img src="https://i.ibb.co/hDgFtPZ/kep1.png" width="600" height="600" /> 

<br />

<img src="https://i.ibb.co/Jn3h1s4/k-p2.png" width="600" height="600" /> 

<br />

<img src="https://i.ibb.co/S7rWfrr/k-p3.png" width="600" height="300" /> 

<br />

## Adatbázis

<br />

### Az Sqlite adatbázist hozunk létre egy python modul segítségével, ennek a pontos neve sqlite3. Tulajdonképpen ennek a modulnak több szerepe is van. Az első táblában eltároljuk annak a személynek a képét, aki majd feltudja oldani az okostükröt. A második táblában eltároljuk annak a személynek a képét, akinek nem sikerült feloldania a tükrünket. Blob-ba tároljuk el ezeket a képeket. A programunk segítségével, ki is kérünk adatokat ebből az adatbázisból időnként, pontosabban megnevezve a képeket. Többféle függvény és eljárás is van ami az adatbázishoz tartozik. Az egyik a kép átalakítása byte-okra egy másik eljárás ,magának az adatbázisnak a létrehozására van, és az utolsó pedig elhelyezi az adott képet az adatbázisban.


 
## Hogy megnézzük felvan e telepítve a python3

<br />

### python3 -V ha ezt beírjuk a terminálba megtudjuk nézni 

<br />

## Ha nincs feltelepítve a python3
### Akkor ezeket kell beírni a terminálba:

### - sudo apt update
### - sudo apt upgrade
### - sudo apt install python3 -y

<br />

## Ha esetleg nem lenne feltelepítve a pip3 a raspberrypi-ra

### akkor ezzel a parancsal megtudjuk tenni: sudo apt-get install python3-pip

<br />

## Hogy feltudjunk telepíteni egy adott module-t

### Ezt a parancsot kell beírni: 
### sudo pip3 install modulneve

## Konkrét példák:

### pip3 install dlib

### sudo apt-get install python3-dev

### sudo apt-get install sqlite3

### sudo apt-get install sqlitebrowser  --> ez egy kimondottan fontos elem és szükséges ahhoz hogy az adatbázist amit létrehoztunk megtudjuk tekinteni a kép fájlokat amiket beletettünk


## Ezekre a modulokra van szükség:
```
face_recognition
cv2
smtplib
json
pillow
newsapi
requests
tkinter
os
email-to
time
sqlite3
dlib
cmake
```

## A modulok feltelepítésénél ezeket a lépéseket is megkell tenni amelyeket a terminálba kell beírni:

### sudo su

### apt-get update

### which python3

### python3 -V

### which pip3

### pip3 -V

### pip3 install cmake

## Ha a dlib feltelepítésével probléma lenne, vagy a face-recognition-al akkor ezeket kell a terminálba beírni:

```
### sudo apt-get install -y --fix-missing \

      build-essential \

      cmake \

      gfortran \

      git \

      wget \

      curl \

      grapgicsmagick \

      libgraphicsmagic-dev \

      libatlas-dev \

      libavcodec-dev \

      libavformat-dev \

      libgtk2.0-dev \

      libjpeg-dev \

      liblapack-dev \

      libswscale-dev \

      pkg-config \

      software-properties-common \

      zip
```




