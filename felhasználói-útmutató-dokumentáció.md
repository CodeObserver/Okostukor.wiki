# felhasználói útmutató/dokumentáció

1.  ### Létrehozunk egy mappát az asztalon, amibe majd beletesszük a program file-t
2.  ### Ebbe az előbbiekben létrehozott mappába, belekell tennünk egy képet arról a személyről, aki majd feltudja oldani a tükröt, valamint a program file-t
3.  ### Telepítenünk kell az összes module-t amely a fejlesztői dokumentáció-ban van leírva, ezt úgy tudjuk megtenni, hogy megnyitunk egy terminált és oda beírjuk azt, hogy sudo pip3 install modulneve és ezt az összes modullal megtesszük
4. ### Ezt követően megnyitjuk a letöltött okostükör programunkat  a mappánkból úgy hogy társítjuk txt file nak így megtudjuk tekinteni a kódot és tudunk rajta szerkeszteni is
5. ### Megtekintjük hogy valami alá van e húzva pirossal a module-k importálásánál ha igen, akkor megtekintjük a fejlesztői dokumentációt, hogy mindent tényleg telepítettünk e megfelelően
6. ### Hozzákell kell csatlakoztatni egy kamerát vagy webkamerát a Raspberrypi-hoz
7. ### Felkell legyen telepítve a raspberrypi-ra sqlite3 és az sqlitebrowser amit ismételten a fejlesztői dokumentációt megtekintve megtudunk tenni
8. ### A programkódban ahol levan írva hogy:eltávolítjuk az elso es a második képet is a mappából, ott alatta az os.remove('') kettő '' között megkell adni azt PATH-t ahonnan a program által létrehozott elso.jpeg-t és masodik.jpeg-t kitudjuk törölni, ezeknek a file-oknak abban a mappában kell lennie, ahol a program is van, (ha nem tettük mappába a program-ot akkor az asztalon kell lennie ezeknek a képeknek)
9. ### A programban van egy sor: a mappánkban ebben az esetben kell lennie egy képnek arról a személyről ... ez alatt van egy olyan változó, hogy pathtoimage ide megkell adni azt az elérési utat, amely egy olyan képhez mutat, ami egy egyénhez vonatkozik aki majd feltudja oldani a tükröt
10. ### Ezt követően a programban van 1 sor: ezt követően,mivel az adatbázisunkban bennevan a kép.. ez alatt az os.path('ide megkell adni ugyanazt az elérési utat, amelyet a 9. pontnál adtunk meg') 
11. ### Programban van 1 sor: 'itt megadjuk azt a PATH-t ahova akarjuk tenni ideiglenesen arról..' ez alatt egy path -nevezetű változó oda megkell adnunk ,azt az elérési utat, ahova akarjuk tenni majd azt a képet, amelyet az adatbázisból kiszedtünk , ez lehetőleg olyan útvonal legyen amely abba a mappába vezet, ahol van a program is
12. ### Az image_of_me változóban megkell adnunk annak a képnek a nevét, amelyet a 11. pontban beletettünk a mappánkba
13. ### 'kitöröljük a mappából a személyről szóló képet, mert már nincs rá szükség' sor alatt van egy os.remove('Ide megadjuk ugyanazt az elérési utat, amelyet a 12. pontban adtunk meg')
14. ### Van egy newsapi nevezetű változunk is a programban oda megkell adnunk egy API key-t amit a newsapi oldalon tudunk kérni ingyenesen ez az url megtalálható a fejlesztői dokumentációban
15. ### resp = 'https://newsapi.org/v2/top-headlines?country= Ide megadjuk annak az országnak a kódját amelyről híreket akarunk kapni&apiKey=Ide pedig megadjuk az API key-ünkket'
16. ### Van egy api_key nevezetű változunk, ahova az idő api-hoz tartozó API key-ünket kell megadnunk, ezt is ingyenesen tudjuk kérni az oldalról amelynek urlje a fejlesztői dokumentációban benne van 
17. ### city_name nevezetű változóban megadjuk annak a városnak a nevét amelyről időjárás információkat akarunk kapni, ez alapjáraton Győr-re van állítva
18. ### Van 1 sor a programban, hogy : 'ezt követően kitöröljük ezt a képet a mappából' ez alatt van az os.remove('ide megkell adnunk azt az útvonalat ami abba a mappába vezet ahol van a program és a végére megkell adni hogy \asd.jpg, hogy kitöröljük azt a képet is')
19. ###  cv2.imwrite('betolakodo.jpg', frame) alatt van egy olyan változó, hogy pathtoimage='Ide megadjuk a mappánkhoz tartozó útvonalat valamint a végére tesszük \betolakodo.jpg' 
20. ### sender_email változóba megkell adnunk azt az email címet amely majd küldeni fogja nekünk egy másik email címünkre, a képet és az időpontot a betolakodóról, akinek nem sikerült feloldania a tükröt
21.  ### rec_email változóba megadjuk azt az email címet ahova fogja küldeni a 20. pontban említett email cím az adatokat
22. ### password változóba megadjuk azt a jelszót, amely a küldő email címhez vonatkozik
23. ### Fontos beállítani a küldő email címnél a biztonsági beállításoknál, hogy ki legyenek kapcsolva amennyire, csak lehet, hogy a program kapjon engedélyt, hogy automatikusan emailt tudjon küldeni
24. ### programban van egy sor: 'Itt megadhatjuk zároljelben hogy milyen üzenetet szeretnénk küldeni' ez alatti változóban megadjuk '' között azt az üzenetet amit elszeretnénk küldeni, hogyha az eredetin akarnánk esetleg változtatni
25. ### Majd pedig ctrl+s gombok lenyomásával elmentjük ezt a py file-t amit txt formátumban nyitottunk meg
