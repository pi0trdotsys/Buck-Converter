<div align="center">

# Buck Converter

**Synchroniczna przetwornica obniżająca napięcie: symulacja, płytka i sterowanie z ESP8266.**

[🇬🇧 English](README.md) · 🇵🇱 Polski

[![CI](https://github.com/pi0trdotsys/Buck-Converter/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/Buck-Converter/actions/workflows/ci.yml)
![ESP8266](https://img.shields.io/badge/ESP8266-NodeMCU%20V2-E7352C?logo=espressif&logoColor=white)
[![Licencja](https://img.shields.io/github/license/pi0trdotsys/Buck-Converter)](LICENSE)

[Raport z projektu (PDF)](report/raport_buck.pdf) · [Zgłoś problem](https://github.com/pi0trdotsys/Buck-Converter/issues)

</div>

Przetwornica typu buck obniża napięcie stałe: bardzo szybko je włącza i wyłącza, a wynik wygładza. Ten projekt studencki obejmuje całość: symulację w LTspice, schemat i płytkę w programie EAGLE ze sterownikiem bramek IR2112 i dwoma tranzystorami IRF540 oraz szkic dla ESP8266, który generuje sygnał sterujący. Możesz się na nim uczyć projektowania przetwornic impulsowych albo potraktować go jako punkt wyjścia do regulatora napięcia lub większego systemu zasilania z mikrokontrolerem.

## Zrzuty ekranu

| Płytka | Schemat |
|:---:|:---:|
| <img src="PCB_layout.png" width="400" alt="Projekt płytki w programie EAGLE z modułem NodeMCU, sterownikiem IR2112, dwoma tranzystorami i trzema złączami śrubowymi"> | <img src="SCH_layout.png" width="400" alt="Schemat w programie EAGLE ze sterownikiem IR2112, tranzystorami Q3 i Q4, cewką L1 i złączem JP3"> |
| Około 81 x 70 mm, narysowana w programie EAGLE | Sterownik IR2112, dwa tranzystory i filtr wyjściowy |

| Symulowany układ | Wyniki symulacji |
|:---:|:---:|
| <img src="LTSpice_layout.png" width="400" alt="Schemat w LTspice ze źródłem 100 V, dwoma tranzystorami IRFP4668, cewką 100 µH, kondensatorem 100 µF i obciążeniem 500 Ω"> | <img src="Vout_I%28L%29.png" width="400" alt="Wykres napięcia wyjściowego i prądu cewki w ciągu pierwszych 2 ms dla pięciu wypełnień PWM"> |
| Dwa tranzystory, 100 V na wejściu, 50 kHz | Napięcie wyjściowe (zielone) i prąd cewki (niebieski) dla wypełnienia D od 0,3 do 0,7 |

## Funkcje

- **Dwa tranzystory zamiast tranzystora i diody:** dolny tranzystor zastępuje zwykłą diodę, co zmniejsza straty.
- **Wejście 24–100 V DC w założeniach:** w symulacji jest 100 V. Tranzystory IRF540 mają dopuszczalne napięcie 100 V, więc górna granica nie zostawia na płytce zapasu.
- **Regulowane napięcie wyjściowe:** zależy od wypełnienia sygnału PWM. W idealnej przetwornicy V_out = V_in × D.
- **Sterowanie z ESP8266:** szkic generuje dwa przeciwne sygnały o częstotliwości około 50 kHz.
- **Dwie symulacje do porównania:** jedna z dwoma tranzystorami, druga z tranzystorem i diodą.
- **Symulacja anteny:** skrypty MATLAB dla anteny typu odwrócone F na 2,45 GHz na płytce drukowanej, czyli druga część projektu.

## Jak zacząć

> **Uwaga:** układ jest projektowany na napięcie do 100 V DC, którego dotknięcie może być niebezpieczne. Zacznij od niskiego napięcia z zasilacza z ograniczeniem prądu.

1. Pobierz pliki:

   ```bash
   git clone https://github.com/pi0trdotsys/Buck-Converter.git
   ```

2. **Symulacja:** otwórz `Generic_Buck_Converter_v2 copy.asc` (dwa tranzystory) albo `Generic_Buck_Converter_v2.asc` (tranzystor i dioda) w programie [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html) i uruchom.
3. **Płytka:** otwórz `buck_converter.sch` i `buck_converter.brd` w programie EAGLE. Płytkę zaimportuje też KiCad.
4. **Sygnał sterujący:** wgraj `PWM_ESP8266/PWM_ESP8266.ino` na ESP8266 z Arduino IDE.
5. **Antena:** uruchom `Fcoplanar_report.m` w MATLAB-ie z dodatkiem Antenna Toolbox.

Pełny opis jest w [raporcie z projektu](report/raport_buck.pdf).

## Jak to działa

Sterownik IR2112 włącza na zmianę dwa tranzystory. Górny (high-side) łączy cewkę z napięciem wejściowym, dolny (low-side) z masą, a cewka i kondensator wygładzają to do stałego napięcia. Im dłużej w każdym cyklu włączony jest górny tranzystor, tym wyższe jest napięcie na wyjściu.

### Połączenia

Napięcie wejściowe podłącza się do X1, wyjście jest na X2, a X3 zasila sterownik. Sygnały sterujące są na złączu JP3. Na płytce nie ma ścieżek między tym złączem a modułem NodeMCU, więc połącz je przewodami.

| Pin JP3 | Sygnał | Pin ESP8266 w szkicu |
|---|---|---|
| 1 | LIN, dolny tranzystor | GPIO4 (D2) |
| 2 | SD, wyłącza sterownik | nieużywany; GPIO0 (D3) jest tylko ustawiony jako wyjście o nazwie ENABLE |
| 3 | HIN, górny tranzystor | GPIO5 (D1) |
| 4 | napięcie wyjściowe z dzielnika R1 i R2 | nieużywany |
| 5 | masa | GND |

### Czas martwy

Oba tranzystory nigdy nie mogą być włączone jednocześnie, bo spowodowałoby to zwarcie zasilania (shoot-through). Czas martwy (dead time) to krótka przerwa między wyłączeniem jednego a włączeniem drugiego tranzystora, gdy oba są wyłączone.

IR2112 nie dodaje tej przerwy: jego dwa wejścia działają niezależnie, więc musi ją zapewnić źródło sygnału PWM. Szkic pracuje z okresem 20 µs i trzyma GPIO5 w stanie wysokim przez 3 µs. Po wyłączeniu GPIO5 zostawia 1 µs, ale GPIO4 wyłącza i GPIO5 włącza bez przerwy. IR2104, podobny sterownik, którego model też jest w tym repozytorium, sam generuje około 520 ns.

### Plan pomiarów

Pomiary mają być wykonane oscyloskopem, także przy 200 kHz i 300 kHz, gdzie pojawiają się ciekawe zjawiska przełączeniowe. Mają odpowiedzieć na pytania:

- Jak zachowują się bramki tranzystorów?
- Które elementy się nagrzewają?
- Gdzie pojawiają się oscylacje (ringing)?
- W jakim zakresie napięcia przetwornica działa stabilnie?

Q1 to tranzystor high-side, a Q2 low-side, tak jak w raporcie. Na płytce są to Q3 i Q4.

| Przebieg | Gdzie | Co pokazuje |
|---|---|---|
| HO (niebieski) | bramka Q1 | Od 0 V do około 15 V względem V_SW (bootstrap). Pokazuje, czy IR2112 poprawnie steruje tranzystorem. |
| LO (zielony) | bramka Q2 | Odwrotność HO, z widocznym czasem martwym. Jeśli jest niższy niż HO, coś jest nie tak z zasilaniem części low-side sterownika. |
| V_SW (pomarańczowy) | między źródłem Q1 a drenem Q2, przed cewką | Najważniejszy: prostokąt od 0 V do V_in z oscylacjami na zboczach. Pokazuje stan obu tranzystorów naraz, ujawnia pasożyty płytki i decyduje o zakłóceniach. |
| I_L (fioletowy) | cewka L1, przez rezystor bocznikowy wpięty szeregowo (na płytce go nie ma, trzeba go dodać) | Trójkąt, który rośnie, gdy włączony jest Q1, a opada, gdy włączony jest Q2. Jego średnia to prąd obciążenia. |

### Zakłócenia (EMI)

EMI to energia, którą układ emituje niecelowo i która przeszkadza innym urządzeniom albo jemu samemu. W przetwornicy pochodzi głównie ze stromych zboczy V_SW, które powodują emisję w paśmie 20–100 MHz. Przy wyższych częstotliwościach przełączania (200–300 kHz) zakłócenia obejmują szersze widmo.

## Notatki z zajęć

Projekt powstał na zajęciach na uczelni i ma dwie części z osobnymi raportami: symulację anteny w MATLAB-ie oraz płytkę z pomiarami. Kolokwium, które odbywa się na drugich zajęciach od końca, też ma dwie części. Ocena zależy od sumy punktów z obu, więc żadnej części nie trzeba zaliczać osobno.

## Technologie

- **Płytka:** sterownik IR2112, dwa tranzystory IRF540, trzy diody 1N4148, moduł NodeMCU V2 (ESP8266)
- **Projekt:** LTspice, EAGLE
- **Kod:** Arduino C++ dla ESP8266, MATLAB dla anteny
- **Raport:** LaTeX

## Dla deweloperów

| Ścieżka | Co zawiera |
|---|---|
| `Generic_Buck_Converter_v2 copy.asc` | symulacja z dwoma tranzystorami, ta z obrazka powyżej |
| `Generic_Buck_Converter_v2.asc` | symulacja z jednym tranzystorem i diodą |
| `buck_converter.cir`, `buck_converter_improved.asc` | wersja z dwoma tranzystorami jako tekstowe netlisty; drugi plik mimo rozszerzenia nie jest schematem |
| `IGP20N65F5.sub`, `IR2104.sub`, `STTH8R06D.sub` | uproszczone modele innych elementów, których żaden z plików powyżej nie używa |
| `buck_converter.sch`, `buck_converter.brd` | schemat i płytka w formacie EAGLE |
| `ir2112.lbr`, `pinhead-2.lbr` | biblioteki elementów EAGLE |
| `PWM_ESP8266/` | szkic, który generuje sygnały PWM |
| `Fcoplanar*.m` | cztery wersje skryptu anteny |
| `report/` | źródło raportu w LaTeX-u i gotowy PDF |

Obie symulacje używają tranzystorów IRFP4668 i idealnych sygnałów bramek zamiast modelu sterownika. Przy każdym pull requeście GitHub Actions buduje raport z pliku `report/raport_buck.tex`.

## Status projektu

Projekt studencki, zmienia się rzadko. W repozytorium nie ma jeszcze pomiarów ani zdjęć gotowej płytki. Znane ograniczenia:

- **Symulacja z dwoma tranzystorami:** sygnał dolnego tranzystora jest włączony razem z górnym, a nie na zmianę z nim. Wykres powyżej pokazuje właśnie taki stan, więc nie traktuj go jako zachowania prawdziwej przetwornicy.
- **Płytka:** zasilanie logiki IR2112 (VDD) jest połączone z jego głównym zasilaniem (VCC). Przy 15 V sterownik potrzebuje na wejściach co najmniej 9,5 V, a ESP8266 daje 3,3 V, więc sygnały wymagają konwertera poziomów.
- **Szkic:** na jednym z dwóch zboczy brakuje czasu martwego (zobacz [Czas martwy](#czas-martwy)).

## Licencja

MIT, zobacz [LICENSE](LICENSE). Nota katalogowa IR2112 w tym repozytorium należy do International Rectifier i nie obejmuje jej licencja MIT.
