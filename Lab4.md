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


1. W Rviz należy widoki obu topiców i w obu zmienić sposób wyświetlania z "Pose" na "Axes" oraz dopasować parametry tak, by obie wersje były widoczne.

1. Program zamknąć należy poleceniem `Ctrl+C` w odpowiednich oknach terminala.

## Struktura systemu

Pierwszy schemat z rqt_graph jest bardziej czytelny jesdnak nie pokazuje połączenia topiców obu wariantów algorytmu z rviz. Zostały one pokazane na drugiej wersji schematu.
![](https://user-images.githubusercontent.com/28408329/80094457-8dc6dd00-8566-11ea-888c-b2068436dc93.png)
![](https://user-images.githubusercontent.com/28408329/80094453-8c95b000-8566-11ea-98a7-4ceb5cf20bc4.png)


## Testy
W ramach testów sprawdzone zostało, czy pozycja końcówki robota obliczona w obu wariantach algorytmu zgadza się z rzeczywistą pozycją robota. W tym celu zmieniana była pozycja robota i porównywana z wizualizacją wyników działania algorytmów. Na poniższych zdjęciach widać, że w obu przedstawionych przypadkach algorytmy działały poprawnie (noKdl krótsze, withKdl dłuższe). Dodatkowo dla pozycji robota spoza dozwolonych wartości określonych w pliku rest.json oba algorytmy wysyłały informacje o błędzie oraz nie wysyłały nowej pozycji robota do rviz.

![](https://user-images.githubusercontent.com/28408329/80094939-6de3e900-8567-11ea-8c76-bf3f8a34c565.png)

![](https://user-images.githubusercontent.com/28408329/80094943-6f151600-8567-11ea-894d-73cd52b7b15a.png)