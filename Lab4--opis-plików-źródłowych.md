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

# 3. Katalog rviz

## 3.1 display.rviz

Jest to plik, w którym znajdują się konfiguracyjne parametry Rviz.

# 4. Katalog yaml

## 4.1 urdf.yaml

Jest to plik, do którego w programie dh_to_urdf.py zapisywane są przetworzone parametry DH.

## 4.2 param.yaml 

W tym pliku znajdują się pozostałe parametry robota (np. wielkość podstawy robota), które potem są wczytywane za pomocą xacro.

# 5. Katalog urdf

## 5.1 dynamic.urdf.xacro

Jedną z pierwszych czynności jest odczytanie parametrów z plików yaml:

    <xacro:property name="props" value="${load_yaml('..//yaml/urdf.yaml')}"/>
    <xacro:property name="param" value="${load_yaml('..//yaml/param.yaml')}"/>

Poźniej następuje zdefiniowanie kolorów, członów oraz stawów.

Jeśli chodzi o człony, można zauważyć, że zdefiniowanie są jego wielkości (za pomocą parametrów zczytanych z plików yaml), koloru, oraz jego początku (ang. origin) opisanego w ten sposób, żeby łączył się on z kolejnym członem.

Natomiast w przypadku stawów każdy z nich ma opisane, który człon jest jego rodzicem oraz dzieckiem, wokół której osi się obraca oraz jego początek (ang.origin), aby było to zgodne z tabelą parametrów DH. Jest również zdefiniowany typ stawów "revolute" wraz z podaniem ograniczeń ruchu.

# 6. Katalog główny

## 6.1 dh.json

Jest to plik, z którego sczytywane są parametry DH.

## 6.2 rest.json

Jest to plik, z którego sczytywane są restrykcje ruchu poszczególnych stawów robota.