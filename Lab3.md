## Instrukcja uruchomienia systemu
Zaleca się korzystać z ROS w wersji Melodic dla Ubuntu 18.04. Aby uruchomić system należy:
1. Pobrać repozytorium do folderu roboczego catkin,
1. W terminalu folderze lab3/src:

        `chmod +x dh_to_urdf.py
         chmod +x noKdl.py
         chmod +x withKdl.py`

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

## Struktura systemu
Dla wersji statycznej struktura składa się z dwóch węzłów: /robot_state_publisher wykorzystuje plik urdf i wysyła te informacje do n_rviz poprzez temat /tf. Schemat wygenerowany rqt_graph:

![](https://user-images.githubusercontent.com/28408329/78796457-a0fa7a00-79b6-11ea-9ed1-03256890b468.png)

Dla wersji dynamicznej struktura rozszerzona jest o jeden węzeł na początku. /joint_state_publisher poprzez temat /joint_states wysyła do /robot_state_publisher informacje o aktualnym położeniu stawów. Schemat wygenerowany rqt_graph:

![](https://user-images.githubusercontent.com/28408329/78796455-9fc94d00-79b6-11ea-926c-40c1201e99df.png)

## Testy
Przetestowane zostało poruszanie robotem z użyciem joint_state_publisher. Kolejnym krokiem w rozwijaniu modelu mogłoby być np dodanie ograniczeń ruchu poszczególnych stawów (by uniknąć kolizji), jednak wykraczało to poza materiał tego laboratorium. Z pomocą rqt_plot został sporządzony wykres zmiennych pozycji poszczególnych stawów po wywołania polecenia "randomize".

![](https://user-images.githubusercontent.com/28408329/78801459-06516980-79bd-11ea-8463-97ab57cdd293.png)

Widać, że temat /joint_states zawiera informacje o aktualnej pozycji wszystkich stawów.