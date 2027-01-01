# ARKA 2.0 – Centrum Kontroli Rodzicielskiej (dawniej CKR)

Lokalne, bezpieczne i lekkie narzędzie dla systemu Windows do zarządzania czasem dzieci przed komputerem – z aplikacją dla rodzica na telefon z Androidem i na komputer.

W przeciwieństwie do oficjalnych rozwiązań firmy Microsoft, ARKA działa na tradycyjnych **kontach lokalnych**. Nie wymaga zakładania dzieciom adresów e-mail, kont online ani podpinania kart płatniczych.

> **ARKA to następca CKR v1.2.** Program został napisany od nowa (w języku Rust): ma nowy wygląd, aplikację rodzica na telefon i dużo więcej zabezpieczeń.

---

## 🌟 Najważniejsze zalety

- **Prywatność – bez chmury.** Żadne dane o aktywności dziecka nie trafiają na serwery zewnętrzne. Komputer dziecka rozmawia wyłącznie z urządzeniami rodzica w **domowej sieci**, a cała komunikacja jest szyfrowana.
- **Rozwiązania systemowe.** ARKA korzysta z wbudowanych mechanizmów Windows (usługa systemowa, zasady systemu, AppLocker, Zapora Windows, oficjalne zasady przeglądarek). Bez sterowników i ukrytych sztuczek.
- **Aplikacja rodzica** na telefon (Android) i na komputer. Kilku rodziców naraz, urządzenia wykrywają się same.
- **Bez opłat.** Całkowicie darmowy program, bez reklam i subskrypcji.
- **Odporna na obejście.** Licznik czasu działa jako usługa Windows: przetrwa restart, zamknięcie okienka i tryb awaryjny. Próby obejścia zasad trafiają do rodzica jako alerty.

## 🛠️ Co potrafi

**Czas przy komputerze**
- dzienny limit (osobno na dni robocze i weekend) oraz godziny bez komputera,
- licznik zapisywany na bieżąco – restart komputera niczego nie zeruje, nowy dzień zaczyna się o północy,
- po czasie: wylogowanie albo wyłączenie komputera (z ostrzeżeniem),
- włączenie komputera poza zasadami → pytanie do telefonu rodzica o zgodę.

**Z telefonu rodzica**
- dodaj/odbierz czas, zgoda na korzystanie (30 min, 1 h, 2 h, do północy), blokada, wylogowanie, wyłączenie, restart, wiadomość do dziecka,
- prośby i wiadomości od dziecka, powiadomienia o ruchach dziecka,
- **kod awaryjny**: 9 cyfr liczonych w telefonie bez internetu – działa tylko na wybranym komputerze i koncie, tylko danego dnia i tylko raz,
- aplikacja chroniona 6-cyfrowym PIN-em lub odciskiem palca; tym samym PIN-em rodzic doda czas bezpośrednio przy komputerze dziecka.

**Blokady** (każda osobno, z opisem „co to zmieni?”)
- instalowanie i uruchamianie nowych programów, Sklep Microsoft, PowerShell, skrypty, Menedżer zadań, rejestr, wiersz polecenia, Panel sterowania, Win+R, pendrive'y, zmiana proxy,
- lista zablokowanych programów i stron, dozwolone foldery i zaufane programy (Chrome, Firefox, OneDrive),
- blokada VPN-ów, proxy i Tora.

**Kontrola treści portali** (można wyłączyć)
- historia kanałów i kont, które dziecko ogląda na YouTube, TikToku, Instagramie, Facebooku, Twitchu, Kicku, X, Reddicie, Pintereście, Threads, Vimeo i Dailymotion, oraz lista odwiedzanych stron i wyszukiwań,
- blokada pojedynczych kanałów i słów – zamiast blokować cały YouTube czy TikTok,
- rozszyfrowywane są **wyłącznie** portale z listy (certyfikat ARKA z ograniczeniem nazw jest nieważny dla banku, poczty czy e-dziennika); dziecko widzi w okienku ARKA informację, że portale są nadzorowane.

## 🚀 Instalacja

**Wymagania:** Windows 10 lub 11, konto dziecka **lokalne i bez uprawnień administratora**, telefon z Androidem 8+ (64-bit) dla aplikacji rodzica.

1. Pobierz z sekcji **Releases** plik `ARKA-Instalator.exe` (i `ARKA-Rodzic.apk` na telefon).
2. **Komputer dziecka:** uruchom instalator ze swojego konta administratora → „KOMPUTER DZIECKA”. W panelu ARKA wybierz konto dziecka, ustaw czas i blokady, a w „Urządzenia rodzica” wyświetl kod parowania.
3. **Telefon rodzica:** zainstaluj `ARKA-Rodzic.apk` (zezwól na instalację z tego źródła), ustaw PIN i wpisz kod parowania. Jeden kod działa 10 minut dla wszystkich urządzeń rodzica.
4. **Komputer rodzica (opcjonalnie):** ten sam instalator → „KOMPUTER RODZICA”.

Aktualizacja: uruchom nowy instalator na komputerze dziecka – ustawienia i parowanie zostają.

## ⚠️ Antywirusy i SmartScreen

ARKA jest napisana w Rust i korzysta tylko z oficjalnych mechanizmów Windows. Mimo to:

- dopóki pliki nie mają podpisu cyfrowego, **Windows SmartScreen** może pokazać ostrzeżenie: kliknij „Więcej informacji” → „Uruchom mimo to”,
- niektóre programy antywirusowe (np. te, które same rozszyfrowują ruch) mogą zgłaszać filtr treści portali. Windows Defender zwykle tego nie robi. W razie zgłoszenia przywróć plik w historii ochrony i dodaj go do wyjątków albo wyłącz „Kontrolę treści portali” w zakładce BLOKADY.

Sumy kontrolne plików są w `SHA256.txt` przy każdym wydaniu.

## 📄 Licencja

Program udostępniany jest bezpłatnie do użytku osobistego i domowego. Modyfikowanie kodu źródłowego oraz redystrybucja zmienionych wersji są zabronione. Pełną treść warunków znajdziesz w pliku [LICENSE.md](LICENSE.md).
