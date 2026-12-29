# Projekt starter

Folder, w którym prowadzisz projekt razem z AI. Zwykły czat zaczyna każdą rozmowę od zera. Tutaj ustalenia są zapisane w plikach, więc AI czyta je na początku i wie, na czym stoicie.

## Pobranie

Otwórz aplikację Claude, zakładkę Code, wybierz folder, w którym trzymasz projekty (np. Dokumenty), i wklej:

> Pobierz szablon z https://github.com/felipes-cell/projekt-starter do nowego folderu o nazwie „moj-projekt”. Usuń z niego historię git szablonu i załóż nową, żeby to był mój osobny projekt. Niczego nie wysyłaj na GitHub. Na koniec powiedz mi, gdzie jest ten folder.

Możesz też kliknąć na GitHubie zielony przycisk Code, potem Download ZIP.

## Pierwsze uruchomienie

1. Zmień nazwę folderu, jeśli chcesz, na nazwę swojego projektu.
2. W zakładce Code otwórz **nową sesję** w tym folderze. Dopiero wtedy Claude wczyta instrukcje i komendy.
3. Wpisz `/_improve` i odpowiadaj na pytania. AI samo wypełni pliki.
4. Poproś o pierwszą konkretną rzecz, np. „Zrób szkic strony głównej”.
5. Na koniec wpisz `/_done`.

## Każdy kolejny dzień

1. **Start:** „Na czym skończyliśmy i co jest teraz najważniejsze?”
2. **Praca:** pisz zwykłymi zdaniami, czego potrzebujesz.
3. **Koniec:** `/_done`. Bez tego ustalenia z rozmowy nie trafią do plików.

## Połączenie z GitHubem (raz)

Potrzebujesz konta na github.com. Potem napisz do Claude:

> Załóż w tym folderze repozytorium git, jeśli go jeszcze nie ma, i połącz je z nowym prywatnym repo na moim GitHubie. Prowadź mnie krok po kroku i pytaj przed każdym wysłaniem.

Możesz to też wyklikać w programie GitHub Desktop: Add Local Repository, potem Publish repository z zaznaczonym „Keep this code private”.

## Słowniczek

| Słowo | Co znaczy |
|---|---|
| Repo | folder projektu, który pamięta historię zmian |
| Git | program, który tę historię zapisuje na Twoim komputerze |
| GitHub | strona, na której leży kopia repo |
| Commit | punkt zapisu, do którego można wrócić |
| Push | wysłanie zapisanych wersji na GitHub |
| Pull | pobranie najnowszej wersji z GitHuba |

## Co jest w środku

| Plik | Po co |
|---|---|
| `projekt.md` | co robisz, dla kogo, za ile i na kiedy |
| `open-loops.md` | sprawy do zamknięcia, najwyżej 10 |
| `decyzje.md` | co wybrano i dlaczego |
| `zasady-pracy.md` | Twoje poprawki, żeby nie powtarzać ich AI |
| `CLAUDE.md` | instrukcja dla AI, na początku jej nie ruszaj |
| `.claude/commands/` | komendy `/_improve` i `/_done` (folder ukryty) |

## Przydatne zdania

- „Najpierw pokaż plan, nic jeszcze nie zmieniaj.”
- „Zapisz to jako decyzję.”
- „Zapamiętaj to na stałe.”
- „Pokaż, co się zmieniło od ostatniego zapisu.”
- „Wróć do wersji sprzed tej zmiany.”

## O czym pamiętać

- Haseł i kluczy nie wklejaj do plików ani do rozmowy.
- Repo ustaw jako prywatne.
- Duże pliki (filmy, modele 3D) trzymaj na dysku w chmurze, a w `projekt.md` wklej link. GitHub nie przyjmuje plików powyżej 100 MB.
- AI się myli. Wymiary, ceny i przepisy sprawdzaj, a przy budowie domu potwierdzaj z architektem.
