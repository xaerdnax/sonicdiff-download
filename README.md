# SonicDiff

**[PL]** Aplikacja desktopowa dla systemu Windows (C# / .NET 8 / WPF) służąca do analizy widma częstotliwości (FFT) plików dźwiękowych, wykrywania sztucznie podbijanych plików bezstratnych (upscaled FLAC/WAV) oraz znajdowania akustycznych duplikatów w lokalnej kolekcji muzycznej. Repozytorium zawiera stronę pobierania oraz gotowe wydanie programu (`SonicDiff.exe`).

**[EN]** A Windows desktop utility (C# / .NET 8 / WPF) designed for audio frequency spectrum inspection (FFT), detecting upscaled lossless files (FLAC/WAV transcoded from lossy formats), and identifying acoustic duplicates across local music libraries. This repository hosts the download page and standalone release (`SonicDiff.exe`).

Pobieranie / Download: [xaerdnax.github.io/sonicdiff-download](https://xaerdnax.github.io/sonicdiff-download/)

---

## Funkcje / Features

* **Analiza widma częstotliwości (FFT):** Badanie realnego pasma przenoszenia utworów (okno Hanna, 4096 próbek) w celu odróżnienia prawdziwych plików bezstratnych od konwertowanych plików stratnych *(Frequency spectrum analysis using a 4096-sample Hann window to separate genuine lossless tracks from upscaled lossy files)*.
* **Akustyczne wykrywanie duplikatów:** Porównywanie sygnatur czasowo-częstotliwościowych nagrań w celu wykrywania duplikatów niezależnie od nazwy pliku, metadanych czy formatu *(Time-frequency acoustic fingerprinting to identify duplicate tracks regardless of filename, tags, or audio format)*.
* **Inspektor spektrogramu:** Podgląd rozkładu energii dźwięku w czasie i częstotliwości (0–22 kHz) wraz ze wskaźnikiem wykrytego punktu odcięcia pasma *(Interactive spectrogram inspector displaying frequency energy over time with detected cutoff markers)*.
* **Wielowątkowe skanowanie biblioteki:** Dodawanie całych folderów lub pojedynczych plików z asynchroniczną analizą w tle i możliwością bezpośredniego czyszczenia duplikatów *(Multi-threaded batch scanning of folders and files with background processing and one-click duplicate cleanup)*.
* **Przełącznik języka PL / EN:** Natychmiastowa zmiana języka interfejsu w trakcie pracy programu *(Instant runtime switching between Polish and English UI)*.

---

## Stack technologiczny / Tech Stack

* **Aplikacja desktopowa / Desktop app:** C#, .NET 8, WPF (XAML)
* **Przetwarzanie sygnału / Audio DSP:** NAudio (dekodowanie PCM, szybka transformata Fouriera - FFT)
* **Strona pobierania / Download page:** HTML5, SVG (GitHub Pages)

---

Autor / Author: **Andrea Kuliberda**
