## Instrukcja uruchomienia systemu
Zaleca się korzystać z ROS w wersji Melodic dla Ubuntu 18.04. Aby uruchomić system należy:
1. Pobrać repozytorium do folderu roboczego catkin,
1. W terminalu folderze lab3/src:

         chmod +x dh_to_urdf.py
         chmod +x noKdl.py
         chmod +x withKdl.py

1. W terminalu w folderze roboczym catkin wpisać polecenie 

        source devel/setup.bash
        roslaunch lab3 display_dynamic.launch

1. Aby uruchomić obie wersje algorytmów w osobnym terminalu: `roslaunch both.launch`

1. W Rviz należy widoki obu topiców i w obu zmienić sposób wyświetlania z "Pose" na "Axes" oraz dopasować parametry tak, by obie wersje były widoczne.

1. Program zamknąć należy poleceniem `Ctrl+C` w odpowiednich oknach terminala.

## Struktura systemu

Pierwszy schemat z rqt_graph jest bardziej czytelny jesdnak nie pokazuje połączenia topiców obu wariantów algorytmu z rviz. Zostały one pokazane na drugiej wersji schematu.
![](https://user-images.githubusercontent.com/28408329/80094457-8dc6dd00-8566-11ea-888c-b2068436dc93.png)
![](https://user-images.githubusercontent.com/28408329/80094453-8c95b000-8566-11ea-98a7-4ceb5cf20bc4.png)


## Testy
Przetestowane zostało poruszanie robotem z użyciem joint_state_publisher. Kolejnym krokiem w rozwijaniu modelu mogłoby być np dodanie ograniczeń ruchu poszczególnych stawów (by uniknąć kolizji), jednak wykraczało to poza materiał tego laboratorium. Z pomocą rqt_plot został sporządzony wykres zmiennych pozycji poszczególnych stawów po wywołania polecenia "randomize".

![](https://user-images.githubusercontent.com/28408329/78801459-06516980-79bd-11ea-8463-97ab57cdd293.png)

Widać, że temat /joint_states zawiera informacje o aktualnej pozycji wszystkich stawów.