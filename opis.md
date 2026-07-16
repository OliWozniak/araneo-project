# Układ zawiera:
- 8x serwa MG90s (Sx)
Napięcie 4.8-6V, maksymalny prąd 700mA
- 3x wyprowadzenia dla LED (LEDx)
- IMU
- RPi Pico 2WH
- stabilizator L78M05CDT (z 7.4V do 5V dla RPi)
https://www.alldatasheet.com/datasheet-pdf/view/22658/STMICROELECTRONICS/L78M05CDT.html
- przetwornica BD9C601EFJ (z 7.4V do 6V dla serw, do 6A)
https://fscdn.rohm.com/en/products/databook/datasheet/ic/power/switching_regulator/bd9c601efj-e.pdf
- OLED (standardowy do Arduino)

# Główne elementy, które mnie martwią:
Ścieżki przetwornicy.
Jakieś noob błędy na płytce.

# Pytania:
1) Czy warto wyprowadzić kilka GPIO w razie czego? -- Tak, na płytkach prototypowych zawsze wyprowadzasz wszystkie GPIO i jakieś zasilania na wszelki wypadek. Tutaj najwygodniej będzie jako goldpiny obok GPIO od RPI (tak równolegle pociągnąć dodatkowe paski)
2) Czy warto coś dołożyć? -- LEDY, opisy złącz i pinów w złączach
3) Czy są rzeczy, które można poprawić? -- Masz niżej
4) Czy wykonanie jest poprawne, czy zostały popełnione błędy na którymś etapie?
5) Gdzie dać te dziury (nie pamiętam jak to się nazywa) do odprowadzania ciepła? -- Przelotki dajesz wszędzie gdzie jest nieciągłość masy. Zazwyczaj obok krytycznych elementów dezejnych i tam gdzie jest mały prześwit dla ścieżki GND. Warto poprowadzić sobie na końcu ścieżki GND, żeby zobaczyć czy główne połączenia są drożne. Tutaj jest więcej intuicji niż nauki, ale większa ilośc rzadko szkodzi. Chociaż u ciebie jest tyle elementów SMD, że to nie jest problemem. Możesz dodać ewentualnie przy przetwornicy


Uwagi:
Otwory montażowe nie muszą mieć opisów, złącza powinny mieć czytelne opisy ze wskazaniem który pin odpowiada za co (dużo to ułatwia pracę)
Do anteny od RPI można dać więcej przestrzeni (chyba że montujesz całkiem na goldpinach)
Trzeba dodać otwory do montażu śrub od IMU. Bez tego będzie sama drgała i dawać przekłamane wyniki. Ewentualnie przylutować na płytce

Przetwornica ma kiepskie odprowadzanie ciepła. Warto żeby przewody wokół przetwornicy były poprowadzone strefami, a nie zwykłymi przewodami. Masz wtedy większą kontrolę ścieżek
Warto prowadzić ścieżki z dala do dławika od przetwornicy, bo może zaszumiać sygnał (nawet jak to jest PWM, po prostu dobry zwyczaj)
Całą przetwornicę da się zrobić na jednej warstwie (wraz z elementami) i warto tak zrobić. Będzie się łatwiej prowadziło ścieżki.
Dużo więcej przelotek do odprowadzania cieła, szczególnie wokół przetwornicy.
Sam polecam ci trochę inną przetwonicę (bo jej używałem i wiem że działa), mianowicie TPS62933. Ogólnie polecam elektronikę od TI bo zazwyczaj mają dobrą dokumentację i w miarę sensowny sprzęt. Podeślę ci moje schematy, żebyś miał gotowca do zobaczenia.

Masz bardzo duży kondensator na wejściu układu, a przetwornica ma wzgk ednie niewielki zakres napięć wejściowych. Ładowanie kondensatora przy włączeniu powoduje Inrush current, który może znacząco podbić napięcie wejściowe. Jest na t kilka rozwiązań, ale jak masz zasilanie z akumulatorów to po prostu usuń ten kondensator. Może przypadkiem spalić przetwornicę, a nie będziesz miał z tej strony pulsowań zasilania. 
https://www.ti.com/lit/an/slva670a/slva670a.pdf

Dodatkowo rozważ dodanie diody Shotthkyego zabezpieczającej przed odwrotną polaryzacją. To nie jest duży koszt, a obroni ciebie przed głupim błędem (a kiedyś będziesz zmęczony i się pomylisz)

[Wątek bez sensu, kłócę się sam ze sobą. Zostaw tą diodę, jest git] Po co Shotky za stabilizatorem LDO? On zbije tobie napięcie i może sprawić że RPI nie wstanie. Już rozumiem po co, ale warto poszukać jak ludzie na forach robią. Czy na pewno będziesz kotzystać z USB? Czy nie warto dodac Debugera SWD? Nie korzystałem za dużo z RPI, warto poczytać na forach jak to jest robione. Często też stabilizatory mają zabezpieczenie przed napięciem wstecznym. Tutaj musisz poczytać. Też jak patrzę na datasheet od RPI to nie owinno to robić żadnego problemu. 
Nie dawaj byle jakich kondensatorów jako kondensatory filtrujące do tej przetwornicy
Z innej sprawy ta przetwornica nie jest LDO. Ma spadek napięcia 2V, co teoretycznie mieści się w zakresie, ale poniżej 7V na wejściu przestanie działać poprawnie. Ja do 3,3V korzystałem z TLV761, nadaje się do używania z kondensatorami ceramicznymi, ale możesz skorzystać też z klasycznych LM1117 (tam lepiej zainwestować w tantale, ale nie trzeba).

Nie wiem czy pico wytrzyma OLED jaki tam zamierzasz włożysz i IMU jednocześnie. Maksymalny prąd jest tam 300mA. Jak będziesz miał większy, to warto dać osobną przetwornicę (zrezygnować z tej na RPI)

Więcej ledów!! (Debug + Informacje o zasilaniu/stanie układu).
Dodaj kondzie 100n na wyjściach zasilania od servo, tak samo do IMU i OLED

Dodaj sobie pomiar napięcia baterii na jakimś kanale ADC na RPI. Może się przydać (zwykły dzielnik rezystorowy).

Uwagi estetyczne:
Jak chcesz żeby był footprint na płytce, ale był on nieobsadzony to jest do tego opcja w kicadzie. Dość przydatne
Podpisuj elementy zawsze w ten sam sposób. Masz jeden kondensator 100n i jeden 0.1u
Raczej nie opłaca się pisać jednostek, bo JLCPCB i tak tego nie trawi i wtedy trzeba ręcznie szukać. Już nie pamiętam jaki był najlepszy sposób.
Pousuwaj niepotrzebne opisy. Dodaj rzeczy z dokumentacji, czasem pomaga to przy projektowaniu (szczególnie jak działasz na jednym monitorze) i potem przy sprawdzaniu. Zapisuj obliczenia. Wiem że to głupie, ale pomaga to popełniać mniej błędów. Warto dzielić płytkę na pod schematy, czasem w powtarzalnych sekcjach można to wykorzystać
