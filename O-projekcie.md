# 1. Opis aplikacji
Aplikacja, którą wykonałem jest aplikacją dietetyczną. Jej głównym zadaniem jest ułatwienie użytkownikowi przestrzeganie stosowanej diety, poprzez samodzielne planowanie posiłku na każdy dzień. Aby odpowiednio zbilansować dzienną dawkę wartości energetycznej aplikacja posiada wszelkie informacje o wskazanych produktach, tj. węglowodany, kalorie, tłuszcz czy białko. Aplikacja jest wyposażona również w funkcję skanera kodów QR, która umożliwia również zapis zeskanowanego produktu do bazy danych. 

# 2. Funkcjonalności
Aplikacja wyposażona jest w następujące funkcje:
* Plan żywieniowy,
* Baza produktów,
* Skanowanie kodu QR,
* Obliczanie wskaźnika wagi BMI,
* Baza zeskanowanych produktów.

# 3. Opis użytych technologii i bibliotek

## • Biblioteka Room
Do tworzenia bazy danych skorzystałem z biblioteki Room. Biblioteka ta zapewnia warstwę abstrakcji ponad SQLite, aby umożliwić płynny dostęp do bazy danych przy jednoczesnym wykorzystaniu pełnej mocy SQLite. Biblioteka pomaga utworzyć pamięć podręczną danych aplikacji na urządzeniu, na którym działa aplikacja. Pamięć podręczna pozwala użytkownikowi wyświetlać spójną kopię kluczowych informacji w aplikacji, niezależnie od tego czy ma on połączenie internetowe.

## • Biblioteka ZXing
Do tworzenia funkcjonalności skanowania kodów QR skorzystałem z biblioteki ZXing. Dzięki tej bibliotece jesteśmy w stanie skanować kody: EAN-8, EAN-13, UPC-A, Code 39, QR Code, UPC-E, Code 93, Data Matrix, Code 128, Codabar, ITF, RSS-14, RSS-Expanded.

## • LocalBroadcastManager
Wykorzystana aby zarejestrować i wysłać transmisje do lokalnych
obiektów w ramach procesu, w tym przypadku było to przesyłanie danych z adaptera
do aktywności.

## • Viewpager
Czyli menedżer układu, który pozwala użytkownikowi przeciągnięciem
palca przewracać strony w lewo i w prawo. Poprawił on ogólny wygląd
aplikacji.

## • Recyclerview
Umożliwił on wyświetlanie dużego zbioru danych w przystępny sposób

## • Android Studio
Środowisko programistyczne w którym tworzony był projekt.
