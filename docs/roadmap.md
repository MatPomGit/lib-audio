# Etapy realizacji

| Etap | Zadanie | Status |
| --- | --- | --- |
| D0 | Struktura, kontrakty i dokumentacja | IN_PROGRESS |
| D1 | Typy danych, walidacja i jednostki (częściowo: offline `AudioChunk` PCM16, testy kontraktowe) | IN_PROGRESS |
| D2 | Jeden lokalny adapter i mockowane testy | NOT_STARTED |
| D3 | Strumieniowanie, synchronizacja i obsługa błędów | NOT_STARTED |
| D4 | E2E na uprawnionym host i odbiorca | NOT_STARTED |

W ścieżce Python potwierdzono jednostkowe działanie `AudioChunk` w izolowanym CI na Pythonie 3.11. Odbiór integracji stereo JVM opisano osobno poniżej. Zakończenie D1 wymaga pozostałych kontraktów i jawnej weryfikacji. Integracja nie powinna uruchamiać modeli ani urządzeń na stałych runnerach bez preflight. Release/Pages są osobno zatwierdzanymi zadaniami. Dokumentacja nie jest dowodem wykonania.

## Najbliższe pakiety prac

**Wersja planu:** 1.1.0 · **Data:** 2026-12-03 · **Priorytet:** P0 (stereo JVM); Python PCM warunkowo

### Stan i dowody

Wariant bilateralny `app-regulation-mobile` korzysta z JAR `lib-audio-stereo` przypiętego do `2d2f9c794ac2393f698ad88ba26a89e7e1d3e6a3`; [CI odbiorcy](https://github.com/MatPomGit/app-regulation-mobile/actions/runs/46293574242) jest zielone. To nie jest pomiar fizycznego toru audio.

### Następny pakiet prac

Utrwalić pin i regresję generatora JVM u odbiorcy: kolejność kanałów, długość bufora, zgodność fragmentów i całego przebiegu. Odbiór Pythonowego `AudioChunk` prowadzić osobno. Mikrofon, VAD, ASR i TTS nie są bramką Androida.

### Kryterium odbioru

Zapisać dokładne rewizje, polecenie i zakres faktycznie wykonanego testu. Walidacja sprzętu, zgoda na badanie i wydanie pozostają odrębnymi bramkami, jeśli dotyczą zadania.
