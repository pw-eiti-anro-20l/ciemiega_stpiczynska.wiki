## Instrukcja uruchomienia systemu
Zaleca się korzystać z ROS w wersji Melodic dla Ubuntu 18.04. Aby uruchomić system należy:
1. Pobrać repozytorium do folderu roboczego catkin,
1. W terminalu folderze lab4/src:

         chmod +x dh_to_urdf.py
         chmod +x inverted_kin.py
         chmod +x oint.py


1. W terminalu w folderze roboczym catkin wpisać polecenie 

        source devel/setup.bash
        roslaunch lab5 inverted_kin.launch

Żeby urochomić trajektorię, w której końcówka robota porusza się po elipsie (po komendzie source devel/setup.bash) należy wpisać:

        roslaunch lab5 circle.launch

Natomiast jeśli chodzi o poruszanie się po prostokącie:

        roslaunch lab5 rectangle.launch

1. Aby uruchomić interpolator w osobnym terminalu:`rosrun lab5 oint.py` 
      * w osobnym terminalu polecenia wpisujemy w formacie `rosservice call /oint -- <j1> <j2> <j3> <qx> <qy> <qz> <qw> <czas> <cokolwiek lub "tri" dla interpolacji nieliniowej>`

1. Program zamknąć należy poleceniem `Ctrl+C` w odpowiednich oknach terminala.

## Struktura systemu

Poniższy rysunek pokazuję strukturę systemu, w którym trajektoria ruchu robota obliczana jest za pomocą odwrotnej kinematyki. Przykładowo jest również pokazana struktura dla ruchu po elipsie (analogicznie byłoby w przypadku prostokąta).
![](https://github.com/klaudiii/images/blob/master/graph_circle.png)

## Testy

W ramach testowania systemu zadano przykładowe położenie końcówki robota i sprawdzono w wizualizacji Rviz, czy robot poruszył się odpowiednio.

![](https://github.com/klaudiii/images/blob/master/proba.PNG)

Dodatkowo również sprawdzono, czy po wykonaniu odpowiednich plików (circle.launch oraz rectangle.launch) końcówka robota poruszała się po odpowiedniej trajektorii.

![](https://github.com/klaudiii/images/blob/master/elipsa.png)

![](https://github.com/klaudiii/images/blob/master/prostokat.png)

Sprawdzono również, czy zadana pozycja jest zgodna z tą obliczoną w pliku point.py. Przy zadaniu wartości x=1, y=0.2 i z=0.1 otrzymaliśmy następujący wykres obliczonych pozycji:

![](https://github.com/klaudiii/images/blob/master/porownanie.PNG)

Widać, że obliczone wartości zgodne są z podanymi.