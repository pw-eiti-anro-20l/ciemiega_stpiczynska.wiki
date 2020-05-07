## Instrukcja uruchomienia systemu
Zaleca się korzystać z ROS w wersji Melodic dla Ubuntu 18.04. Aby uruchomić system należy:
1. Pobrać repozytorium do folderu roboczego catkin,
1. W terminalu folderze lab4/src:

         chmod +x dh_to_urdf.py
         chmod +x path_maker.py
         chmod +x jint.py
         chmod +x jcmd.py
         chmod +x oint.py


1. W terminalu w folderze roboczym catkin wpisać polecenie 

        source devel/setup.bash
        roslaunch lab4 display_dynamic.launch

1. Aby uruchomić interpolator w osobnym terminalu: `rosrun lab4 jint.py` lub `rosrun lab4 oint.py` w przypadku pewnego układu w przestrzeni operacyjnej
      * w przypadku polecenia z węzłem oint w Rviz należy odznaczyć RobotModel oraz dodać "Pose" z zakładki "/oint_pose" oraz w widoku zmienić z "Arrow" na "Axes"
      * w osobnym terminalu polecenia wpisujemy w formacie `rosservice call /int -- <j1> <j2> <j3> <czas> <cokolwiek lub "tri" dla interpolacji nieliniowej>` lub, aby użyć jcmd: 'rosrun lab4 jcmd.py <j1> <j2> <j3> <czas> <cokolwiek lub "tri" dla interpolacji nieliniowej>', a w przypadku interpolacji pewnego układu w przestrzeni operacyjnej `rosservice call /oint -- <j1> <j2> <j3> <qx> <qy> <qz> <qw> <czas> <cokolwiek lub "tri" dla interpolacji nieliniowej>`

1. Aby śledzić trajektorię należy w osobnym terminalu wpisać `rosrun lab4 path_maker.py` 

1. Program zamknąć należy poleceniem `Ctrl+C` w odpowiednich oknach terminala.

## Struktura systemu

Pierwszy schemat z rqt_graph jest bardziej czytelny jednak nie pokazuje połączenia topicu path_maker z rviz. Zostało ono pokazane na drugiej wersji schematu.
![](https://user-images.githubusercontent.com/28408329/81092509-f9169480-8f00-11ea-8cbe-a0ce147ebe50.png)
![](https://user-images.githubusercontent.com/28408329/81092508-f9169480-8f00-11ea-971f-a3dd6da9ecd4.png)

W wersji z węzłem oint część schematu rqt_graph, dotycząca omawianej część wygląda następująco:
![](https://github.com/klaudiii/images/blob/master/anro_wykrespop.png)


## Testy
W ramach testów poruszano robotem wydając odpowiednie komendy i sprawdzano, czy jego wizualizacja w rviz wraz z trajektorią ruchu końcówki robota zgadza się z oczekiwaniami. Wyniki jednego z takich testów w rviz przedstawiono na rysunku:

![](https://user-images.githubusercontent.com/28408329/81092503-f7e56780-8f00-11ea-9f45-c49fb3d77e8f.png)

Sprawdzono również sposób poruszania się układu kartezjańskiego:

![](https://github.com/klaudiii/images/blob/master/anro1.PNG)

Dodatkowo przy pomocy narzędzia rqt_plot sprawdzono jak zmieniają się pozycje poszczególnych jointów robota dla tego samego polecenia w przypadku interpolacji liniowej i nieliniowej. Zgodnie z oczekiwaniami, w pierwszym przypadku zmieniały się one liniowo, a w drugim nieliniowo, co widać na poniższych rysunkach.

Interpolacja liniowa:

![](https://user-images.githubusercontent.com/28408329/81092507-f87dfe00-8f00-11ea-87c0-26c7132cff78.png)

Interpolacja nieliniowa:

![](https://user-images.githubusercontent.com/28408329/81092511-f9af2b00-8f00-11ea-90ff-3cb5706fb3e0.png)

Tak samo przy użyciu rqt_plot sprawdzono jak zmieniają się pozycje układu kartezjańskiego. Tak jak w przykładzie z układem robota, w pierwszym przypadku zmieniały się one liniowo, a w drugim nieliniowo. Przedstawione jest to poniżej.

Interpolacja liniowa: 

![](https://github.com/klaudiii/images/blob/master/pozycja%20liniowa.png)

Interpolacja nieliniowa:

![](https://github.com/klaudiii/images/blob/master/pozycja%20nieliniowa.png)