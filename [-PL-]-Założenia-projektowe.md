# Barcamp.io

Wersja robocza - będzie przetłumaczona na angielski :)

## Problemy
* Brak koordynacji imprez w mieście - kilka imprez w jednym tygodniu, a w innych tygodniach bieda
* Potrzebny jeden kolektor danych o imprezach - co kiedy i za ile
* Firma nie wie na co wydać hajs - jeśli jest sponsorem - bo jest wiele nowych eventów
* Wielki spam na FB - nie ma przejrzystych dat - kalendarza - przykład - Fackup night i GDG w tym samym dniu w lokalach o podobnych nazwach. 

## Rozwiązanie
* Kolektor eventów - po wejściu na stronę podpowiadamy miasto - gps
* Obserwacja wybranego/ych barcampów i powiadomienia o nadchodzących wydarzeniach
* Każdy bez rejestracji może dodać event - link do wydarzenia na FB - jedziemy po graph api - można tylko dodać kategorie - tagi.
* Mapa i kalendarz eventów przedstawią graficznie gdzie danego dnia odbywa się barcamp lub inna impreza
* Cotygodniowy update na email z wybranych tagów

## Monetyzacja
* Utrzymujemy z własnej kieszeni, nic z tego nie mamy
* Bierzemy kasę tylko na utrzymanie, jesteśmy transparentni w wydatkach
* $ od sponsorów
* $ od organizatorów

## Zasada działania serwisu
* przechowujemy kopię eventy z FB
* możemy grupować pojedyncze eventy w serie
* automatyczna aktualizacja z FB (proces uruchamiany u nas albo trigger od FB)
* Przy dodaniu eventu tworzony jest kafelek - user ma jedynie wyełnić kategorie - np technologie itp... kazdy tag będzie i tak przez nas prawdzany - potem będziemy rozpoznawac po nazwach - np. przypisywac chmurę tagów
* Po wybraniu miasta pokazujemy wszystkie eventy ustalone chronologicznie - z prawej strony mamy menu z tagami - wtedy filtrujemy
* widoki - kafelki/mapa/kalendarz - prosty interfejs 


## Technologie

**Javascript:**
* ReactJS - jako komponenty
* Webpack - app builder
* Flux - szyna danych w aplikacji
* Redux - przechowywanie stanu

**Szyna danych:**
* REST/API
* http://reactivex.io/ - jako przyszłość 

**Backend:**


## Domena i inne techniczne
* Domena barcamp.io - uwaga dns się odświeża ponad 30 godzin
* Repozytorium na github - organizacja barcampio
* Przewidywany ruch przez pierwsze miesiące - 50 userów do max 100 dlatego:
* Serwer Digital Cloud - 10$ - jedziemy z konta sptq bo mam tak jeszcze 100$ 
* Obraz wersji serwera trzymamy w dockerze - jak będzie potrzeba skalowalności to stawiamy load balancer
* Baza na osobnym obrazie dockera


