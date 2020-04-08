## Instrukcja uruchomienia systemu
Zaleca się korzystać z ROS w wersji Melodic dla Ubuntu 18.04. Aby uruchomić system należy:
1. Pobrać repozytorium do folderu roboczego catkin,
1. W terminalu w folderze roboczym catkin wpisać polecenie `source devel/setup.bash`,
1. W osobnym terminalu wpisać:
   * Dla wersji statycznej: `roslaunch lab2 display_static.launch`,
   * Dla wersji ruchomej:
      * `roslaunch lab2 display_dynamic.launch`,
      * w osobnym terminalu: `roslaunch lab2 control.launch`,
1. Program zamknąć należy poleceniem `Ctrl+C` w odpowiednich oknach terminala.

## Struktura manipulatora
Manipulator składa się z czterech członów i trzech stawów:
* człon 0 - nieruchoma podstawa,
* człon 1 - niewidoczny, co wynika z parametrów DH,
* człon 2 - prostopadłościenne ramię,
* człon 3 - pozwala na zaobserwowanie ruchu stawu 3.

Wszystkie stawy obracają się pod dowolnym kątem wokół osi z. Manipulator przedstawiono na rysunku:

![](https://user-images.githubusercontent.com/28408329/78796460-a0fa7a00-79b6-11ea-9e00-a9d2b27b5797.jpg)
dfghgfddsdfxhcythg
