# Fejlesztői dokumentáció
## Hogy megnézzük felvan e telepítve a python3
python3 -V ha ezt beírjuk a terminálba megtudjuk nézni 
## Ha nincs feltelepítve a python3
Akkor ezeket kell beírni a terminálba:

- sudo apt update
- sudo apt upgrade
- sudo apt install python3 -y

## Ha esetleg nem lenne feltelepítve a pip3 a raspberrypi-ra
akkor ezzel a parancsal megtudjuk tenni: sudo apt-get install python3-pip

## Hogy feltudjunk telepíteni egy adott module-t

Ezt a parancsot kell beírni: 
sudo pip3 install modulneve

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

sudo su

apt-get update

which python3


python3 -V

which pip3

pip3 -V

pip3 install cmake

## Ha a dlib feltelepítésével probléma lenne, vagy a face-recognition-al akkor ezeket kell a terminálba beírni:
```
sudo apt-get install -y --fix-missing \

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

pip3 install dlib

sudo apt-get install python3-dev

sudo apt-get install sqlite3

sudo apt-get install sqlitebrowser

## A newsapihoz tartozó url itt található

https://newsapi.org/
Ahogy rámentünk az oldalra rákell kattintanunk a 'Get APi Key' gombra
ezt követően kitöltjük ez azt oldal-t ami betöltött, megadjuk mi legyen a fiókunk neve
megadjuk azt is,hogy mi az email címünk mi legyen a jelszó, és elfogadjuk a feltételeket
Ezt követően fogunk kapni egy email-t amit ha belépünk az email fiókunkba és visszaigazoljuk akkor
meg is lesz a saját API-keyünk

És azt az API key-t kell odatenni amit a felhasználói útmutató mondd pl 15. pontjában

## Az időjárás (weather API) -hoz tartozó fiókot itt tudunk létrehozni:
[EZ a link](https://home.openweathermap.org/users/sign_up)
Azt kitöltjük majd a létrehozott fiókhoz emailben ha visszaigazoljuk autómatikusan fogunk kapni majd egy 

API key-t amit oda kell megadnunk amit a felhasználói dokumentáció ír le a 16. pontjában

## Ha bármilyen probléma előjön 

Akkor ezt újraolvasva, valamint a felhasználói dokumentációt javaslom átnézésre, hogyha nem oldja meg ez sem a problémát, akkor a code-t javaslom részletes átnézésre, ott majdnem minden sor külön megvan magyarázva hogy hova mit kell írni és minek mi a szerepe


