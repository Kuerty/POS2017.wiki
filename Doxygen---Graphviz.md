**Poradnik jak zainstalować doxygena oraz graphviz.**
* Graphviz - jak sama nazwa wskazuje przydatny programik do tworzenia grafów w dokumentacji.
* Wchodzimy na strone www.doxygen.org zakładka Downloads i ściągamy plik pod Windowsa: doxygen-1.8.13-setup.exe1
* Następnie wchodzimy na strone www.graphviz.org zakładka Downloads klikamy agree i wybieramy wersje pod windowsa : Stable and development Windows Install packages, ściągamy graphviz-2.38.zip i rozpakowujemy go w wybranym folderze.
* Instalujemy doxygena
* Teraz przed włączeniem doxygena potrzebujemy jeszcze zmiennej środowiskowej Path tak jak w przypadku opencv. Wchodzimy do naszego folderu gdzie rozpakowaliśmy graphviz i wchodzimy w folder bin. Kopiujemy ścieżkę, i tak jak poprzednio. Prawym na mój komputer - Właściwości - Zaawansowane ustawienia systemu - Zmienne środowiskowe - Wybieramy zmienną Path i po średniku dodajemy naszą ścieżke do graphviz\bin.
* Odpalamy doxywizard.
* Teraz ważna rzecz. Z tego co zrozumiałem z filmiku w Step 1: Specify the working directory from which doxygen will run. Tutaj musimy wybrać folder w którym on będzie sobie te pliki mielił, inaczej mówiąc jeżeli podamy katalog z naszym projektem i tej dokumentacji bedzie sporo to może nam wszystkie pliki z tego folderu usunąć, także polecam stworzyć folder( u mnie "doxygen working area") gdzie program bedzie miał miejsce na wszystkie swoje operacje.
* Project name : POS2017
* Source code directory : wybieramy nasz folder z plikami źródłowymi
* Destination directory : jest to miejsce gdzie program będzie nam wypluwał to co wygeneruje ( u mnie "doxygen output")
* Klikamy Next
* Zaznaczamy All Entities
* Zaznaczamy język C++ jeżeli nie jest już zaznaczony jako domyślny
* Ważne żeby był zaznaczony HTML - może być plain HTML
* LaTeX jak ktoś chce zobaczyć pliki wynikowe w LaTeXie domyślnie można wyłączyć
* Klikamy next
* Zaznaczamy opcje Use dot tool from the GraphViz package (zaznaczamy wszystkie grafy - a co tam)
* Klikamy next
* Tutaj to już jest magia troche dużo rzeczy do wybrania, można się troche pobawić i zobaczyć co nam będzie najbardziej potrzebne ale z poradnika poleacm wejść w zakładke dot i zaznaczyć CLASS_DIAGRAMS, HAVE_DOT, UML_LOOK, CALL_GRAPH, CALLER_GRAPH.
* Klikamy next
* Teraz możemy już rozpocząć generowanie dokumentacji poprzez Run doxygen
* Jak się skończy klikamy SHOW HTML output aby zobaczyć jak wygląda nasza dokumentacja w przegladarce
* Nie przestraszcie się pustej pierwszej strony - trzeba wejść w klasy bądź pliki
* Teraz musze ogarnąć jak pisać komentarze aby można to było zobaczyć w doxygenie
* Jak coś ogarne pojawi sie update albo następny poradnik.
* Film z którego korzystałem : https://www.youtube.com/watch?v=mgVgZjaeNkw


*polecam też to: http://info.wsisiz.edu.pl/~sulewskp/doxygen/generowanie.html
https://www.stack.nl/~dimitri/doxygen/manual/commands.html#cmdbrief
https://www.stack.nl/~dimitri/doxygen/manual/docblocks.html
/idzik