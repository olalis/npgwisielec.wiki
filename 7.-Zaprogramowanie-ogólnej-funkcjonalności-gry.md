Naszym kolejnym etapem po zaprojektowaniu interfejsu graficznego do zrealizowania, który został wyznaczony przez nas wcześniej było zaprogramowanie logiki naszej gry oraz wyświetlania jej zasad. Prace trwały od 21.04.2020 i zakończyły się wcześniej niż przewidywaliśmy bo już 25.04.2020. Dzięki temu mieliśmy więcej czasu dokładnie sprawdzić działanie naszej gry i nanieść ewentualne poprawki. Za prace w tym etapie odpowiedzialny był Daniel Węgrzynowski.

Przy programowaniu logiki gry koniecznym było odczytywanie działań użytkownika i tak koniecznym było skorzystanie z funkcji:
- koniec_btn.clicked.connect(self.koniec) - która powoduje wywołanie funkcji koniec, gdy przycisk koniec_btn zostanie naciśnięty
- self.ustaw_kat(self.comboBox_kat.currentText()) - odczytanie kategorii która jest ustawiona domyślnie jako pierwsza 
  self.comboBox_kat.activated[str].connect(self.ustaw_kat) - odczytanie kategorii po dokonaniu wyboru z ComboBoxa
- self.podaj_edt.returnPressed.connect(self.odczytaj)  - odczytanie tekstu podanego przez użytkowniku po naciśnięciu klawisza Enter
- self.actionWyswietl_zasady_gry.triggered.connect(self.zasady) - wywołanie funkcji zasady po kliknięciu akcji "Wyświetl zasady gry" wybranej z paska zadań

W naszym projekcie dodaliśmy następujące funkcje:
- koniec - zamyka aplikację po wciśnięciu przycisku koniec
- rozpoczecie - czynności które muszą być wykonane przy rozpoczęciu gry takie jak: ustawienie liczby prób, ustawienie wyniku początkowego równego 0, wylosowanie hasła z bazy danych uwzględniając ustawienia kategorii i poziomu trudności, wypisanie komunikatu o pozytywnym wyniku losowania hasła, ustawienie hasła jako ciąg znaków "*" o długości wylosowanego hasła, wyświetlenie wyniku, utworzenie pustych list przechowywujących wykorzystane litery oraz zgadnięte litery
- czy_wygrana - zainicjalizowanie zmiennej zgadniete, która jest inkrementowana gdy litery są odgadnięte, jeśli zmienna zgadniete przechowuje wartość równą długości hasła w oknie komunikatów wypisywane jest powiadomienie o wygraniu gry
- wynik_koncowy - funkcja która realizuje ideę mnożnika zdobytych punktów po odgadnięciu hasła w zależności od poziomu trudności
- odczytaj - funkcja która odczytuje tekst wprowadzany przez użytkownika(obojętnie czy z małych czy z dużych liter), jeśli podany tekst to pojedynczy znak oraz wcześniej nie podaliśmy tego znaku funkcja sprawdza czy znak znajduje się w haśle; jeśli tak, wyświetla się komunikat o "sukcesie" oraz podane litery w haśle zostają odkryte, jeśli nie, wyświetla się komunikat o "pudle" oraz maleje liczba prób. W obu przypadkach użytkownik otrzymuje informacje o wykorzystanych przez niego literach. Jeśli podano wykorzystaną literę wyświetlany jest odpowiedni komunikat oraz gdy długość podanego tekstu jest różna od 1 wyświetla się komunikat o podaniu błędnych danych.
- ustaw_kat - funkcja ustawiająca kategorię hasła na podstawie rozwijanej listy (ComboBoxa)
- ustaw_pt - funkcja ustawiająca poziom trudności na podstawie rozwijanej listy (ComboBoxa)
- zasady - funkcja otwierająca okno z zasadami gry

Do funkcjonalności wyświetlania zasad gry koniecznym było zaprojektowanie widżetu. Zostało to wykonane ponownie z użyciem PyQt Designer, co przyśpieszyło znacznie pracę. Okno zawiera:
- tytuł o treści "Zasady Gry"
- tekst z zasadami gry, który został utworzony na początku pracy z projektem 

Po wrzuceniu kodu na GitHuba każdy członek zespołu sprawdził działanie na swoim komputerze. Kolejny raz problemem okazało się ucinanie tekstu, które było wynikiem różnych ustawień skalowania w Windowsie. Po kilku zmianach rozmiaru udało się otrzymać zadawalający efekt.