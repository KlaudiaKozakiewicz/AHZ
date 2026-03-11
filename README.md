# Analiza przeżycia dla raka piersi

## Opis projektu
Projekt dotyczy analizy czasu do zdarzenia w kontekście rokowania pacjentek z węzłowo dodatnim rakiem piersi. Celem pracy było zbudowanie i interpretacja modeli proporcjonalnych hazardów Coxa w celu oceny wpływu wybranych czynników klinicznych na ryzyko wystąpienia zdarzenia w czasie. W analizie wykorzystano dane pacjentek z randomizowanego badania klinicznego German Breast Cancer Study Group (GBSG). Zbiór danych `gbsg` pochodzi z pakietu `survival` w środowisku `R` i zawiera informacje kliniczne oraz demograficzne dotyczące 686 pacjentek z rakiem piersi z przerzutami do węzłów chłonnych.

## Zastosowane metody
Analiza została przeprowadzona w środowisku `R` i obejmuje:
- eksploracyjną analizę danych,
- przygotowanie zmiennych do modelowania,
- estymację modeli proporcjonalnych hazardów Coxa,
- porównanie modeli, wybór modelu końcowego i interpretację.

## Wyniki
Końcowy model Coxa pozwolił wyciągnąć następujące wnioski:
- terapia hormonalna wiąże się ze spadkiem intensywności wystąpienia zdarzenia o ok. 32%,
- większa liczba zajętych węzłów chłonnych znacząco zwiększa ryzyko zdarzenia (trzykrotnie przy >5 węzłach),
- wyższe stężenie receptorów progesteronowych wiąże się z niewielkim spadkiem intensywności zdarzenia.

## Uruchomienie
Analizę można odtworzyć, uruchamiając kod w środowisku `R`. Dane wykorzystywane w projekcie dostępne są w pakiecie `survival`.
