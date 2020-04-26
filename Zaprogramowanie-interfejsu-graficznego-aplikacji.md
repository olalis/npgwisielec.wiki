Od 14.04.2020 do 20.04.2020 w naszym projekcie realizowany były prace związane z zaprogramowaniem okna naszej aplikacji przy użyciu PyQt5. Odpowidzialnym za prace w tym etapie był Daniel Węgrzynowski. W tym celu, aby przyśpieszyć pracę skorzystaliśmy z dostępnych narzędzi PyQt5-Tools a mianowicie PyQt Designer. Umożliwia ono w bardzo prosty i szybki sposób projektować okna graficzne aplikacji okienkowych.

Po lewej stronie PyQt Designer znajduje się pasek z elementami które możemy użyć przy budowie naszego okna. Aby dodać wybrany element musimy go przeciągnąć do naszego okna ustalając jego położenie. Dodatkowo mamy możliwość ustawienia tytułu wyświetlanej aplikacji, dodania ikony aplikacji a także dosyć szczegółową edycje rozmiaru elementów, edycje czcionki, jej rozmiaru a także koloru.

Do utworzenia naszego okna skorzystaliśmy z następujących elementów;
- PushButton - przyciski "Rozpocznij grę" oraz "Koniec"
- ComboBox - listy rozwijane "Kategoria" i "Poziom trudności"
- QLineEdit - okna tekstowe wyświetlające Hasło oraz Komunikaty
- Label - podpisy wymienionych wcześniej elementów oraz napis "Wisielec"

Utworzony został również pasek zadań z sekcjami : Menu, Statystyki, Zasady gry i do każdej z nich dodane zostały odpowiednie sekcje: Zapisz i Wczytaj grę, Pokaż statystyki oraz Wyświetl zasady gry.

Okno posiada więc:
- tytuł "Wisielec"
- rozwijane listy kategorii oraz poziomu trudności haseł, z których dokonujemy wyboru ustawień
- pole tekstowe do wyświetlaniu wyniku
- przycisk rozpoczynający grę
- pole tekstowe do wyświetlania hasła w odpowiedni sposób (nieodgatnięte litery to "*")
- pole tekstowe do wyświetlania komunikatów (sukces/pudło w odgadywaniu liter, błędne wprowadzone dane itp.)
- pole tekstowe do podawania znaków przez użytkownika
- przycisk kończący grę

Gdy nasze okno było już gotowe należało zapisać plik. Utworzony plik jest w formacie .ui, z którego następnie został utworzony plik zawierający kod w formacie .py. Było to możliwe dzięki komendzie wpisanej w konsole:
pyuic5 -x wisielec.ui -o wisielecapp.py

Następnie zostały przeprowadzone testy u każdego z członka czy okno wyświetla się w sposób prawidłowy. Tutaj spotkaliśmy się z problemem, gdyż napisy zostały obcięte. Po wielu próbach zmieniania rozmiaru okna oraz czcionki znaleźliśmy przyczynę problemu. Była to różnica w ustawieniach skalowania w Windowsie. Początkowo była projektowana na ustawieniach s skali 100%, jednak 3 z 4 członków zespołu miało ustawione na 125% jako zalecane na swoich laptopach. Przyjeliśmy że większość osób ma właśnie takie ustawienia więc dopasowaliśmy rozmiary i następnie każdy jeszcze raz sprawdził wyświetlanie okna i wszystko było już w jak najlepszym porządku. 