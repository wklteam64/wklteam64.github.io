---
layout: post
title: PROMYK 3.60sx i 3.60sxm - co nowego w bramce Art-Net/sACN DMX512
author: WKL TEAM64
---

## Wprowadzenie

**PROMYK 3.60sx** to nowa wersja oprogramowania bramki Art-Net PROMYK 3.60. Płyta główna i obudowa (121 × 47 × 34 mm, z otworami do montażu na kratownicy lub w szafie rack) się nie zmieniły. Zmieniło się oprogramowanie i jego możliwości: bramka obsługuje teraz także protokół **sACN (E1.31)**, każde złącze DMX512 może pracować jako wyjście albo wejście, a całą konfigurację wykonuje się z poziomu przeglądarki internetowej. Wersja **3.60sxm** dodatkowo obsługuje protokół **RDM** na obu portach.

![PROMYK 3.60sx](https://wklteam64.github.io/img/sx-front_p360_w.jpg)

## Najważniejsze cechy

- dwie linie DMX512 (DX0 i DX1), łącznie 1024 kanały DMX, każdy port obsługuje do 32 urządzeń DMX512
- protokoły **Art-Net** i **sACN**, wybierane osobno dla każdego złącza
- tryby pracy złączy **TX**, **RX** i **TX/RX**, ustawiane osobno dla DX0 i DX1
- obsługa 254 Universe
- konfiguracja przez wbudowaną stronę www (Chrome, Firefox, Safari, Edge)
- zabezpieczenie zapisu konfiguracji przyciskiem **CONFIG** na obudowie
- podgląd na żywo danych odbieranych z sieci (sekcja **RADAR**)
- separacja galwaniczna od komputera
- złącze śrubowe **RDX0** do podłączenia modułu radiowego DMX512 bez otwierania obudowy
- 32-bitowy procesor ARM bez systemu operacyjnego, oprogramowanie napisane w C i asemblerze
- współpraca z Windows, macOS, Linux, Android, iOS, iPadOS
- biała obudowa (inny kolor na specjalne zamówienie)

## Ustawienia fabryczne

Po wyjęciu z pudełka bramka działa od razu, bez otwierania strony konfiguracyjnej:

| Parametr | Wartość |
|---|---|
| Adres IPv4 / maska | 192.168.1.30 / 255.255.255.0 |
| Strona konfiguracyjna | http://192.168.1.30 |
| DX0: protokół / Universe / typ pracy | Art-Net / 0 / TX |
| DX1: protokół / Universe / typ pracy | Art-Net / 1 / TX |

Wystarczy nadać komputerowi adres z tej samej podsieci (np. 192.168.1.2, maska 255.255.255.0) i w aplikacji DMX512 ustawić wysyłanie Art-Net na Universe 0 i 1. Stronę www otwiera się dopiero wtedy, gdy trzeba zmienić adres, numery Universe, protokół lub typ pracy złącza.

## Strona konfiguracyjna www

Po wpisaniu adresu IPv4 bramki w przeglądarce wyświetla się strona podzielona na cztery sekcje:

- **USTAWIENIA** - aktualny stan zapisany w pamięci flash: wersja oprogramowania, numer seryjny, tryb pracy, licznik zapisów, adres IPv4, maska, adres MAC oraz protokół, Universe i typ pracy dla DX0 i DX1
- **RADAR** - podgląd na żywo danych DMX512 odbieranych z sieci (odświeżany co ok. 3 sekundy): nazwa i adres IP nadawcy, numer Universe oraz wartości kanałów 1-8. Pozwala sprawdzić, czy aplikacja nadaje na właściwy Universe, bez podłączania lamp
- **EDYCJA** - formularz zmiany adresu IPv4, maski (/24, /16, /8) oraz protokołu, Universe i typu pracy dla każdego złącza
- **PODSUMOWANIE** - zestawienie zmian, które zostaną zapisane

![Strona konfiguracyjna PROMYK 3.60sx](https://wklteam64.github.io/img/sx-web-all.png)

Zapis wymaga fizycznego dostępu do urządzenia. Po kliknięciu **ZAPISZ KONFIGURACJĘ** i potwierdzeniu trzeba nacisnąć i przytrzymać przez co najmniej 1 sekundę przycisk **CONFIG** z tyłu bramki. Bez tego pojawi się komunikat *Zapis anulowany* i ustawienia się nie zmienią. Dzięki temu nikt nie zmieni konfiguracji bramki zdalnie przez sieć.

## Tryby pracy złączy: TX, RX, TX/RX

![Wybór trybu pracy złącza](https://wklteam64.github.io/img/sx-web-wybor-pracy.png)

| Tryb | Kierunek danych | Zastosowanie |
|---|---|---|
| **TX** | sieć (Art-Net/sACN) → DMX512 | sterowanie lampami z aplikacji lub konsolety sieciowej |
| **RX** | DMX512 → sieć (Art-Net/sACN) | wprowadzenie sygnału ze sterownika DMX512 do aplikacji (QLC+, MagicQ) lub do innej bramki |
| **TX/RX** | wybierany automatycznie | do złącza podłączany jest na zmianę sterownik albo lampy |

- W trybie **TX**, gdy dane z sieci przestaną przychodzić, bramka powtarza ostatnią ramkę i światła zachowują ostatni stan.
- W trybie **RX** bramka wysyła odebrane kanały w Art-Net jako broadcast, a w sACN jako multicast. Sterownik musi nadawać co najmniej 100 kanałów.
- W trybie **TX/RX** bramka po włączeniu przez 5 sekund nasłuchuje linii; jeśli jest sygnał ze sterownika, odbiera go, a jeśli nie, nadaje dane z sieci.

Ciekawa możliwość: jeśli jedno złącze pracuje w RX, a drugie w TX z tym samym protokołem i numerem Universe, bramka przekazuje sygnał DMX512 z jednego złącza na drugie, także bez podłączonej sieci LAN.

## Art-Net IN i sACN IN

Tryb RX otwiera nowe zastosowania bramki. Do złącza DX0 lub DX1 można podłączyć sterownik DMX512, a PROMYK prześle jego sygnał przez sieć do aplikacji. Przydaje się to, gdy:

- sterownik stoi w innym pomieszczeniu niż komputer i nie da się poprowadzić kabla DMX512,
- sterownik nie ma wyjścia Art-Net, sACN ani USB (albo nie ma sterowników dla danego systemu),
- chcemy zwizualizować lub sprawdzić sygnał ze sterownika w aplikacji,
- trzeba przenieść pokaz ze starej konsoli do nowej aplikacji.

W sACN IN bramka wysyła dane multicastem, więc tę samą linię DMX512 może odbierać jednocześnie kilka komputerów bez wpisywania adresu IP bramki.

## Protokół sACN

sACN (Streaming ACN, E1.31) to alternatywa dla Art-Net, w niektórych aplikacjach występuje pod nazwą *E1.31*. Protokół wybiera się na stronie www osobno dla każdego złącza, więc np. DX0 może pracować w sACN, a DX1 w Art-Net.

| Złącze | Universe sACN | Adres multicast | Port UDP |
|---|---|---|---|
| DX0 | 1 | 239.255.0.1 | 5568 |
| DX1 | 2 | 239.255.0.2 | 5568 |

Na co zwrócić uwagę:

- w sACN Universe numerowane są od **1**, a nie od 0 jak w Art-Net,
- komputer, bramki i konsole sACN powinny być w jednej przewodowej podsieci (zalecana 192.168.1.0/24),
- w aplikacji DMX512 trzeba wskazać kartę LAN, inaczej system może wysłać multicast przez Wi-Fi,
- Wi-Fi nie nadaje się do przesyłania multicastu sACN; tablet lub telefon lepiej ustawić na sACN unicast (adres IP bramki) albo na Art-Net,
- firewall nie może blokować portu UDP 5568, a switch nie może blokować multicastu (IGMP snooping).

Instrukcja zawiera przykłady konfiguracji sACN dla **QLC+**, **Freestyler X2**, **ChamSys MagicQ** i **grandMA dot2 onPC**.

## PROMYK 3.60sxm i RDM

Wersja **3.60sxm** obsługuje protokół **RDM** (Remote Device Management, ANSI E1.20-2010) na obu portach. RDM dodaje do DMX512 komunikację zwrotną po tym samym kablu, a Art-Net przenosi komunikaty RDM przez sieć. Z aplikacji obsługującej RDM można:

- odczytać listę urządzeń podłączonych do linii, ich nazwy, producenta i wersję oprogramowania,
- zdalnie zmienić adres startowy DMX512 lampy bez wchodzenia na drabinę,
- zmienić tryb pracy urządzenia (np. 3- lub 8-kanałowy),
- włączyć identyfikację, czyli miganie wybranej lampy,
- odczytać stan urządzenia: temperaturę, czas pracy, błędy.

RDM musi obsługiwać zarówno aplikacja, jak i lampy. Splittery, wzmacniacze i moduły radiowe DMX512 zwykle nie przenoszą RDM, a sACN nie przenosi RDM w ogóle (do tego służy osobna norma RDMnet).

## Porównanie wersji

| Funkcja | 3.60 | 3.60sx | 3.60sxm |
|---|:---:|:---:|:---:|
| Art-Net | ✔ | ✔ | ✔ |
| sACN (E1.31) | - | ✔ | ✔ |
| Tryby TX / RX / TX/RX dla każdego złącza | - | ✔ | ✔ |
| Konfiguracja przez stronę www z RADAR | - | ✔ | ✔ |
| Zatwierdzanie zapisu przyciskiem CONFIG | - | ✔ | ✔ |
| RDM (ANSI E1.20) | - | - | ✔ |
| Kolor obudowy | czarna | biała | biała |

## Podsumowanie

PROMYK 3.60sx to ta sama sprawdzona bramka 3.60, ale z dużo większymi możliwościami: obsługuje Art-Net i sACN, każde złącze może być wyjściem albo wejściem DMX512, a konfigurację i diagnostykę wykonuje się w przeglądarce. Wersja 3.60sxm dodaje RDM, czyli zdalne zarządzanie lampami. Pełny opis z przykładami konfiguracji aplikacji jest w instrukcji na stronie [Instrukcje](https://wklteam64.github.io/manual.html).
