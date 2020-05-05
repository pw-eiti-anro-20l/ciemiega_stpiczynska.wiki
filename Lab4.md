## Instrukcja uruchomienia systemu
Zaleca się korzystać z ROS w wersji Melodic dla Ubuntu 18.04. Aby uruchomić system należy:
1. Pobrać repozytorium do folderu roboczego catkin,
1. W terminalu folderze lab4/src:

         chmod +x dh_to_urdf.py
         chmod +x path_maker.py
         chmod +x jint.py
         chmod +x jcmd.py
         chmod +x pliki_Klaudii.py


1. W terminalu w folderze roboczym catkin wpisać polecenie 

        source devel/setup.bash
        roslaunch lab4 display_dynamic.launch

1. Aby uruchomić interpolator w osobnym terminalu: `rosrun lab4 jint`
      * w osobnym terminalu polecenia wpisujemy w formacie `rosservice call /int -- <j1> <j2> <j3> <czas> <cokolwiek lub "tri" dla interpolacji nieliniowej>` lub, aby użyć jcmd: 'rosrun lab4 jcmd.py <j1> <j2> <j3> <czas> <cokolwiek lub "tri" dla interpolacji nieliniowej>'

1. Program zamknąć należy poleceniem `Ctrl+C` w odpowiednich oknach terminala.

## Struktura systemu

Pierwszy schemat z rqt_graph jest bardziej czytelny jesdnak nie pokazuje połączenia topicu path_maker z rviz. Zostało ono pokazane na drugiej wersji schematu.
![](https://user-images.githubusercontent.com/28408329/80094457-8dc6dd00-8566-11ea-888c-b2068436dc93.png)
![](https://user-images.githubusercontent.com/28408329/80094453-8c95b000-8566-11ea-98a7-4ceb5cf20bc4.png)


## Testy
W ramach testów poruszano robotem wydając odpowiednie komendy i sprawdzano, czy jego wizualizacja w rviz wraz z trajektorią ruchu końcówki robota zgadza się z oczekiwaniami. Wyniki jednego z takich testów w rviz przedstawiono na rysunku:

![](https://user-images.githubusercontent.com/28408329/80094939-6de3e900-8567-11ea-8c76-bf3f8a34c565.png)

![](https://user-images.githubusercontent.com/28408329/80094943-6f151600-8567-11ea-894d-73cd52b7b15a.png)

Dodatkowo przy pomocy narzędzia rqt_plot sprawdzono jak zmieniają się pozycje poszczególnych jointów robota dla tego samego polecenia w przypadku interpolacji liniowej i nieliniowej. Zgodnie z oczekiwaniami, w pierwszym przypadku zmieniały się one liniowo, a w drugim nieliniowo, co widać na poniższych rysunkach.
Interpolacja liniowa:

Interpolacja nieliniowa: