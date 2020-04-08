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