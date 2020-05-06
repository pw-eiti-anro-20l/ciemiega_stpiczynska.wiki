# 1. Katalog src

## 1.1 path_maker.py

W tym pliku przeliczana oraz wysyłana na topic jest trasa końcówki robota. Parametry sczytywane są z pliku dh.json a ograniczenia ruchu poszczególnych członów z pliku rest.json. Za pomocą poleceń:

          tz = translation_matrix((0, 0, d))
          rz = rotation_matrix(data.position[2], zaxis)
          tx = translation_matrix((a, 0, 0))
          rx = rotation_matrix(al, xaxis)
          T3 = concatenate_matrices(rx, tx, rz, tz)

obliczana jest pozycja poszczególnych członów.

## 1.2 jint.py

W tym pliku wykonywany jest algorytm interpolacji ruchu robota w wersji liniowej lub nieliniowej. Algorytm przyjmuje parametry 

         start_j, last_j, time, current_time, i

gdzie dla wartości i = 'tri' działa interpolacja nieliniowa, a dla innych wartości liniowa.

## 1.3 jcmd.py

Ten plik wprowadza alternatywny wysyłania argumentów do algorytmu z programu jint.py

## 1.4 oint.py

W tym pliku wykonywany jest algorytm interpolacji ruchu układu kartezjańskiego w wersji liniowej lub nieliniowej. W tym pliku najpierw sprawdzane jest, czy możliwa jest interpolacja, jeśli nie zwraca status False. Jeśli było to możliwe, dokonywane jest interpolacja, a na koniec jej status jest zmieniany na True.

# 2. Katalog srv

## 2.1 jint_control.srv

W tym pliku określone są parametry dla programu jint.py

## 2.2 oint_control.srv

W tym pliku określone są parametry dla programu oint.py