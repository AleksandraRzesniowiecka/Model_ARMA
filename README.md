# Modelowanie szeregu czasowego ARMA
### Opis projektu

Projekt to kompleksowe badanie analityczne oparte na rzeczywistych danych historycznych, mające na celu modelowanie dynamiki cen akcji spółki Google (Alphabet). Wykorzystując modele klasy ARMA (Autoregressive Moving Average), analiza sprawdza, czy na podstawie przeszłych notowań można opisać strukturę i zachowanie giełdowego szeregu czasowego.
Dokument udowadnia umiejętność pracy z finansowymi szeregami czasowymi, przeprowadzania transformacji danych (dekompozycja, sprowadzanie do stacjonarności) oraz rygorystycznej diagnostyki modeli statystycznych i analizy własności szumu.

### Zakres analizy

W ramach projektu sformułowano i zrealizowano cztery kluczowe etapy:
*   **Badanie stacjonarności i dekompozycja:** Analiza trendów (liniowych i stochastycznych) oraz sezonowości, a także stabilizacja wariancji za pomocą transformacji Boxa-Coxa (logarytmowania) i różnicowania rzędu pierwszego.
*   **Identyfikacja modelu:** Wybór optymalnych parametrów dla modelu ARMA na podstawie weryfikacji kryteriów informacyjnych (m.in. AIC, BIC)[cite: 1].
*   **Estymacja i ocena dopasowania:** Estymacja parametrów wybranego modelu ARMA(1,0) Metodą Największej Wiarygodności oraz ocena stabilności z wykorzystaniem symulacji Monte Carlo i empirycznych linii kwantylowych.
*   **Diagnostyka szumu:** Weryfikacja założeń dotyczących reszt modelu: ich średniej (test t-Studenta), homoskedastyczności (testy Levene'a i ARCH), niezależności (test Ljung-Boxa) oraz normalności rozkładu (testy Kołmogorowa-Smirnowa, Shapiro-Wilka).

### Kluczowe wnioski

*   Surowe notowania giełdowe są niestacjonarne, jednak po zastosowaniu transformacji logarytmicznej i różnicowania z powodzeniem uzyskano stacjonarny szereg stóp zwrotu (log-zwrotów).
*   Estymacja parametrów ARMA(1,0) wykazała, że wpływ poprzednich cen na bieżące jest nieistotny statystycznie, co potwierdza, że proces wykazuje cechy błądzenia losowego.
*   Reszty wytypowanego modelu posiadają średnią bliską zeru i nie wykazują autokorelacji, co oznacza, że skutecznie wychwycono liniowe zależności z danych, pozostawiając błąd o charakterze białego szumu.
*   Mimo dobrego ogólnego dopasowania, w danych wciąż występują zjawiska typowe dla rynków finansowych: okresowe skupiska zmienności (efekt ARCH) oraz odstępstwa od idealnego rozkładu normalnego na rzecz tzw. "grubych ogonów".

### Źródło i przygotowanie danych

Projekt bazuje na dziennych notowaniach akcji spółki Google na rynku amerykańskim, pozyskanych z serwisu Stooq (plik `goog_us_d.csv`). Zbiór obejmuje 486 obserwacji kalendarzowych z okresu od 02.02.2022 do 02.05.2023. W ramach czyszczenia danych zidentyfikowano braki wynikające z dni wolnych od sesji giełdowych (152 dni – weekendy i święta w USA). Wartości te zostały z powodzeniem uzupełnione metodą interpolacji liniowej, co pozwoliło wygenerować kompletny i ciągły szereg czasowy.

### Środowisko i technologie

Projekt został zrealizowany z wykorzystaniem języka **Python** i jego ekosystemu analitycznego.
Wykorzystane moduły i techniki:
*   `pandas` - do wczytywania ramki danych, weryfikacji jej kompletności i ciągłości próbkowania.
*   `numpy` (m.in. `numpy.interp`) - do matematycznej interpolacji brakujących informacji w szeregu kalendarzowym.
*   Narzędzia i testy statystyczne - wykorzystane do sprawdzania założeń dystrybucyjnych i dopasowania (m.in. testy Dickeya-Fullera, Levene'a, ARCH, Ljung-Boxa).
*   Biblioteki wizualizacyjne - użyte do stworzenia precyzyjnych wykresów gęstości, dystrybuanty, funkcji ACF/PACF, wykresów Q-Q oraz rozbudowanych symulacji trajektorii z liniami kwantylowymi.
