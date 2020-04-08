1. Pliki źródłowe w katalogu launch:

1.1 Plik control.launch:

   Plik ten służy do włączenia GUI za pomocą którego można sterować stawami tworzonego robota.

1.2 Plik display_static.launch

   W tym pliku tworzymy dwa węzły o nazwach "robot_state_publisher" oraz "rviz":

`    <node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher"/>`
    `<node name="rviz" pkg="rviz" type="rviz" args ="-d $(arg rvizconfig)" required="true"/>`
   
   Ma to na celu uruchomienie w programienie Rviz modelu robota opisanego w pliku static.urdf.xacro.
   Jednocześnie za pomocą xacro wczytujemy parametry robota.

1.3 Plik display_dynamic.launch

    Jest to plik analogiczny do tego opisanego w punkcie 1.2, z tą róźnicą, że uruchamiany jest program opisany w pliku dynamic.urdf.xacro (czyli ten, w którym uwzględnione jest poruszanie stawami).

