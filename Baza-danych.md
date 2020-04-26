Od 14.04.2020 do 17.04.2020 trwały prace nad zaprojektowaniem bazy danych oraz stworzeniu funkcji odpowiedzialnych za jej obsługę. W pliku "baza.py" zaimplementowano model a następnie cztery funkcje. Po uruchomieniu programu tworzona jest baza danych znajdująca się w pliku "wisielec.db" do której dodano dane z plików csv. Za prace na tym etapie odpowiedzialna była Aleksandra Lis.
Model bazy danych składa się z trzech tabel powiązanych ze sobą:
* Poziom:
    * * id
    * * poziom (kolejne pola zawierają nazwy poziomów trudności)
* Kategoria:
    * id
    * kategoria (kolejne pola zawierają nazwy kategorii)
* Hasło:
    * id
    * poziom (jest to klucz obcy do pola id w tabeli Poziom)
    * kategoria (jest to klucz obcy do pola id w tabeli Kategoria)
    * hasło (kolejne pola zawierają hasła które są przypisane do konkretnego poziomu oraz kategorii)
Kolejno zostały utworzone funkcje odpowiedzialne za odczyt danych z plików csv oraz :
1. czy_jest - używana w funkcji czytaj_dane, sprawdza czy w katalogu projektu znajdują się pliki o podanej nazwie z rozszerzeniem csv 
2. czytaj_dane - używana w funkcji dodaj_dane, odczytuje z pliku csv (o ile funkcja czy_jest zwróci wartość True) dane i zwraca je w formie listy list aby umożliwić ich dodanie do bazy danych
3. dodaj_dane - używana w funkcji polacz, dodaje dane otrzymane od czytaj_dane do bazy danych
4. polacz - główna funkcja odpowiedzialna za stworzenie bazy danych i dodaniu danych do niej za pomocą powyższych funkcji. W kodzie zawarte są dwie wersje tej funkcji: testowa (ułatwiająca prace w trakcie tworzenia aplikacji, każdorazowo podczas uruchamiania programu tworzona jest nowa baza danych) oraz końcową (wykorzystywana w gotowej aplikacji, tworzy bazę danych tylko gdy nie istnieje)
Po dodaniu utworzonego kodu na GitHuba każdy z członków sprawdził czy baza danych jest poprawnie tworzona. Użyto do tego programu DB Browser for SQLite. Nie wykryto żadnych błędów.