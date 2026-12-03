# Etapy realizacji

| Etap | Zadanie | Status |
| --- | --- | --- |
| D0 | Struktura, kontrakty i dokumentacja | IN_PROGRESS |
| D1 | Typy danych, walidacja i jednostki (częściowo: offline `AudioChunk` PCM16, testy kontraktowe) | IN_PROGRESS |
| D2 | Jeden lokalny adapter i mockowane testy | NOT_STARTED |
| D3 | Strumieniowanie, synchronizacja i obsługa błędów | NOT_STARTED |
| D4 | E2E na uprawnionym host i odbiorca | NOT_STARTED |

Dotychczas potwierdzono wyłącznie jednostkowe działanie `AudioChunk` w izolowanym CI na Pythonie 3.11. Zakończenie D1 wymaga pozostałych kontraktów i jawnej weryfikacji. Integracja nie powinna uruchamiać modeli ani urządzeń na stałych runnerach bez preflight. Release/Pages są osobno zatwierdzanymi zadaniami. Dokumentacja nie jest dowodem wykonania.

## Najbliższe pakiety prac

**Wersja planu:** 1.0.0 · **Data:** 2026-12-03 · **Priorytet:** P1 (kolejny etap po P0)
**Szacunek:** 2–3 PR do odbioru zaplanowanego zakresu. To liczba pakietów pracy, nie procent gotowości ani gwarancja wydania.

### Punkt wyjścia

0.1.0: Pythonowy `AudioChunk` PCM16 offline oraz osobny Kotlinowy `EngineeringStereoSignal`. Akwizycja i funkcje mowy są planowane.

Wersja źródłowa zapisana w metadanych: `0.1.0`.

Źródła: [main b7fbeb47a8](https://github.com/MatPomGit/lib-audio/commit/b7fbeb47a89bb84e3adc84b0d18400159ba99c12) · [README](https://github.com/MatPomGit/lib-audio/blob/b7fbeb47a89bb84e3adc84b0d18400159ba99c12/README.md) · [PROJECT_STATE.yaml](https://github.com/MatPomGit/lib-audio/blob/b7fbeb47a89bb84e3adc84b0d18400159ba99c12/PROJECT_STATE.yaml) · [kod](https://github.com/MatPomGit/lib-audio/blob/b7fbeb47a89bb84e3adc84b0d18400159ba99c12/src/lib_audio/capture/pcm.py).

### Kolejność realizacji

1. **Pierwsze zadanie.** Oddzielnie zbudować wheel i JAR, odtworzyć testy PCM16 i stereo. Sprawdzić czas bloku, kolejność i liczbę kanałów, długość bufora oraz zgodność renderowania całego przebiegu i fragmentów.
2. **Weryfikacja.** Dodać udokumentowany przykład offline z syntetycznym WAV albo jednym dotychczasowym odbiorcą. Opisać, co rzeczywiście współdzielą ścieżki Python i Kotlin; nie zakładać identycznych API.
3. **Odbiór i dalszy zakres.** Dopiero po tym wybrać jeden lokalny adapter. VAD, ASR i TTS tylko po potwierdzeniu potrzeby i zasad obsługi danych; brak automatycznego wysyłania nagrań.

### Kryterium zamknięcia

Pakiet albo minimalny przepływ offline zweryfikowany poza checkoutem, udokumentowane testy na docelowym SHA i jeden opisany przypadek użycia. Walidacja urządzenia wyłącznie tam, gdzie jest wymagana przez zakres. Stabilne wydanie wymaga dodatkowo niezależnej recenzji, licencji, zgodności kontraktu, autoryzacji oraz testu instalacji wydanego artefaktu.
