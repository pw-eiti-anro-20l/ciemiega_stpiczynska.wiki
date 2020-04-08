# 1. Pliki źródłowe w katalogu launch:

## 1.1 Plik control.launch:

   Plik ten służy do włączenia GUI za pomocą którego można sterować stawami tworzonego robota.

## 1.2 Plik display_static.launch

   W tym pliku tworzymy dwa węzły o nazwach "robot_state_publisher" oraz "rviz":

    <node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher"/>
    <node name="rviz" pkg="rviz" type="rviz" args ="-d $(arg rvizconfig)" required="true"/>
   
   Ma to na celu uruchomienie w programienie Rviz modelu robota opisanego w pliku static.urdf.xacro.
   Jednocześnie za pomocą xacro wczytujemy parametry robota.

## 1.3 Plik display_dynamic.launch

   
 Jest to plik analogiczny do tego opisanego w punkcie 1.2, z tą róźnicą, że uruchamiany jest program opisany w pliku dynamic.urdf.xacro (czyli ten, w którym uwzględnione jest poruszanie stawami).


# 2. Pliki źródłowe w katalogu src

## 2.1 Plik dh_to_urdf.py

W tym pliku zostałą utworzona funkcja convert_to_urdf() na początku której zdefiniowane jest z jakiego pliku zostaną odczytane dane i do jakiego zostaną zapisane.
W dalszej kolejność zczytywane są dane (parametry DH robota) i na podstawie wzorów obliczona jest macierz przekształcenia jednorodnego:

            tz = translation_matrix((0, 0, d))  
            rz = rotation_matrix(theta, z_axis)    
            tx = translation_matrix((a, 0, 0))  
            rx = rotation_matrix(alpha, x_axis)  

            dh_matrix = concatenate_matrices(tz, rz, tx, rx)  

Z niej można odczytać takie paramtry takie jak np. j_xyz oraz l_rpy, które w odpowiedniej formie zapisane są do plik urdf.yaml.

Na koniec programu dana funkcja jest wywoływana.

# 3. Pliki w katalogu rviz

## 3.1 Plik display.rviz

Jest to plik, w którym znajdują się konfiguracyjne parametry Rviz.

# 4. Pliki w katalogu yaml

## 4.1 Plik dh.json

Jest to plik, z którego w programie dh_to_urdf.py zczytywane są parametry DH.

## 4.2 Plik urdf.yaml

Jest to plik, do którego w programie dh_to_urdf.py zapisywane są przetworzone parametry DH.

## 4.3 Plik param.yaml 

W tym pliku znajdują się pozostałe parametry robota (np. wielkość podstawy robota), które potem są wczytywane za pomocą xacro.

# 5. Pliki w katalogu urdf

## 5.1 Plik static.urdf.xacro

Jedną z pierwszych czynności jest odczytanie parametrów z plików yaml:

    <xacro:property name="props" value="${load_yaml('..//yaml/urdf.yaml')}"/>
    <xacro:property name="param" value="${load_yaml('..//yaml/param.yaml')}"/>

Poźniej następuje zdefiniowanie kolorów, członów oraz stawów.

Jeśli chodzi o człony, można zauważyć, że zdefiniowanie są jego wielkości (za pomocą parametrów zczytanych z plików yaml), koloru, oraz jego początku (ang. origin) opisanego w ten sposób, żeby łączył się on z kolejnym członem.

Natomiast w przypadku stawów każdy z nich ma opisane, który człon jest jego rodzicem oraz dzieckiem, wokół której osi się obraca oraz jego początek (ang.origin), aby było to zgodne z tabelą parametrów DH.

## 5.2 Plik dynamic.urdf.xacro

Ten plik jest analogiczny do pliku static.urdf.xacro, z tą róźnicą, że jest tam zdefiniowany inny typ stawów. Mianowicie:

`  <joint name="joint2" type="continuous">`

W ten sposób umożliwione jest użytkownikowi za pomocą GUI sterowanie stawami.