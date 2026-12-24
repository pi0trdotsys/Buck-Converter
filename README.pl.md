# Buck Converter

**Step-down (buck) converter design project · Projekt przetwornicy obniżającej napięcie**

[🇬🇧 English](README.md) · 🇵🇱 Polski

[![License](https://img.shields.io/github/license/pi0trdotsys/Buck-Converter)](LICENSE)

Projekt synchronicznej przetwornicy typu **Buck** (obniżającej napięcie) oparty na sterowniku bramek IR2112 i dwóch tranzystorach mocy MOSFET IRF540. Projekt obejmuje symulację w **LTspice**, schemat i płytkę w programie **Eagle** oraz szkic dla ESP8266, który generuje sygnał PWM.

## Schematy i wyniki

### 🔌 Schemat LTSpice
![Schemat LTSpice](LTSpice_layout.png)

### 🖥️ Schemat Eagle
![Schemat Eagle](SCH_layout.png)

### 🗺️ Layout PCB
![Layout PCB](PCB_layout.png)

### 📊 Wyniki symulacji
Przebiegi V(vout) oraz I(L1) dla wypełnienia PWM D = 0.3 – 0.7:
![Vout i prąd cewki](Vout_I%28L%29.png)

## ⚙️ Funkcje (cechy projektu)

- Napięcie wejściowe: 24–100 V DC w założeniach, 100 V w symulacji. Tranzystory IRF540 mają dopuszczalne napięcie 100 V, więc górna granica nie zostawia na płytce zapasu
- Napięcie wyjściowe: regulowane (zależnie od PWM)
- Topologia: półmostek H z przetwornicą typu Buck
- Sterowanie: sygnał PWM (np. z ESP8266)
- Główne elementy na płytce: sterownik IR2112, 2× MOSFET IRF540, 3× dioda 1N4148, moduł NodeMCU V2 (ESP8266)

## Stos technologiczny

- Symulacja **LTspice**: schematy `Generic_Buck_Converter_v2.asc` (tranzystor i dioda) oraz `Generic_Buck_Converter_v2 copy.asc` (dwa tranzystory, ten z obrazka powyżej), oba z tranzystorami IRFP4668 i idealnymi sygnałami bramek zamiast modelu sterownika
- Tekstowe netlisty wersji z dwoma tranzystorami: `buck_converter.cir` i `buck_converter_improved.asc`
- Modele innych elementów, których żaden z tych plików nie używa: `IGP20N65F5.sub`, `IR2104.sub`, `STTH8R06D.sub`
- **Eagle**: schemat i płytka (`buck_converter.sch`, `buck_converter.brd`, biblioteki `ir2112.lbr`, `pinhead-2.lbr`)
- Szkic **ESP8266** do PWM w `PWM_ESP8266/PWM_ESP8266.ino`
- Skrypty **MATLAB** (`Fcoplanar*.m`)
- Raport w **LaTeX** w katalogu `report/` (skompilowany: `report/raport_buck.pdf`)

## Pierwsze kroki

1. Otwórz w LTspice `Generic_Buck_Converter_v2 copy.asc` (dwa tranzystory) lub `Generic_Buck_Converter_v2.asc` (tranzystor i dioda). `buck_converter_improved.asc` to mimo rozszerzenia tekstowa netlista, a nie schemat.
2. Otwórz `buck_converter.sch` / `buck_converter.brd` w Eagle, aby obejrzeć schemat i PCB.
3. Wgraj `PWM_ESP8266/PWM_ESP8266.ino` na ESP8266. Szkic steruje GPIO5 (D1) i GPIO4 (D2) jako wyjściami komplementarnymi przy około 50 kHz (okres 20 µs, GPIO5 w stanie wysokim przez 3 µs), z dead time tylko na jednym z dwóch zboczy (zobacz [Dead time](#dead-time-️)). GPIO0 (ENABLE) jest ustawiony jako wyjście, ale szkic jeszcze go nie używa.
4. Pełny raport: [`report/raport_buck.pdf`](report/raport_buck.pdf).

## 🔌 Zastosowanie

Ten projekt może być użyty jako:

- regulator napięcia do zasilania urządzeń elektronicznych,
- baza do nauki projektowania przetwornic impulsowych,
- część większego systemu zasilania (np. z mikrokontrolerem IoT),
- zakres napięcia, w którym przetwornica działa stabilnie

## ⚡ Co zostanie zmierzone i przeanalizowane?

Jak zachowują się bramki tranzystorów?
Które elementy się nagrzewają?
Gdzie pojawiają się dudnienia?

## 📏 Pomiary

Pomiary wykonywane są oscyloskopem. Przy częstotliwościach **200 kHz i 300 kHz** pojawiają się
interesujące zjawiska przełączeniowe, które zostaną szczegółowo przeanalizowane.

## Dead time ⏱️

W mostku z dwoma tranzystorami (high-side + low-side) nigdy nie mogą być włączone jednocześnie - spowodowałoby to zwarcie zasilania (shoot-through).

Dead time to krótka przerwa między wyłączeniem jednego a włączeniem drugiego tranzystora, gdy oba są wyłączone jednocześnie.

IR2112 na płytce sam go nie dodaje: jego wejścia high-side i low-side działają niezależnie, więc przerwę musi zapewnić źródło PWM. Szkic z tego repozytorium zostawia 1 µs po wyłączeniu GPIO5, ale GPIO4 wyłącza i GPIO5 włącza bez przerwy. (IR2104, czyli sterownik z modelu `.sub`, generuje sprzętowo ~520 ns).

## Przebiegi do zbadania 📊

Q1 to tranzystor high-side, a Q2 low-side, tak jak w raporcie. Na płytce są to Q3 i Q4.

1. **HO** 🔵 - bramka Q1 (high-side). Przechodzi między 0 V a ~15 V względem V_SW (bootstrap). Pozwala sprawdzić czy IR2112 poprawnie steruje tranzystorem.

2. **LO** 🟢 - bramka Q2 (low-side), komplementarny do HO z widocznym dead time. Jeśli amplituda jest mniejsza niż HO, problem z zasilaniem części low-side drivera.

3. **V_SW** 🟠 - węzeł między źródłem Q1 a drenem Q2, czyli wyjście mocy przed cewką. Najważniejszy przebieg - prostokąt 0 V / V_in z ringiem na zboczach. Ujawnia pasożyty PCB, decyduje o EMI, pokazuje stan obu tranzystorów jednocześnie.

4. **I_L** 🟣 - prąd przez cewkę, mierzony przez rezystor bocznikowy (shunt) szeregowo z L1 (na płytce go nie ma, trzeba go dodać). Kształt trójkątny: rośnie gdy Q1 ON, opada gdy Q2 ON. Wartość średnia odpowiada V_out = V_in × D.

## EMI (Electromagnetic Interference) 📡

EMI to zakłócenia elektromagnetyczne - niecelowo emitowana energia, która interferuje z innymi urządzeniami lub samym układem. W przetwornicy głównym źródłem są strome zbocza V_SW, które powodują emisję w paśmie 20–100 MHz. Przy wyższych częstotliwościach przełączania (200–300 kHz) zakłócenia obejmują szersze widmo.

## 📋 Ocena z projektu

Projekt składa się z dwóch części, do których przygotowujemy osobne raporty:
- **a)** Symulacja anteny (MATLAB)
- **b)** Płytka PCB i pomiary

## 📝 Kolokwium

- Odbywa się na **drugich zajęciach od końca**
- Dwie części (odpowiadające częściom projektu)
- Ocena na podstawie **sumy punktów** z obu kolokwiów - każde z osobna nie musi być zaliczone

## Status projektu

Stabilny / niska aktywność.

## Licencja

MIT - zobacz [LICENSE](LICENSE).
