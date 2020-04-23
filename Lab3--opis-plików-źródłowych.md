# 1. Katalog launch:

## 1.1 display_dynamic.launch

   Plik uruchamia 3 węzły: "robot_state_publisher", "joint_state_publisher" oraz "rviz":

    <node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher"/>
    <node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher"/>
    <node name="rviz" pkg="rviz" type="rviz" args ="-d $(arg rvizconfig)" required="true"/>
   
   Ma to na celu uruchomienie w programienie Rviz modelu robota opisanego w pliku dynamic.urdf.xacro oraz sterowanie nim przy pomocy GUI. Jednocześnie za pomocą xacro wczytywane są parametry robota.

## 1.2 noKdl.launch

   Uruchamia algorytm do przeliczania pozycji robota bez użycia KDL oraz do wysyłania obliczonej pozycji do Rviz.

## 1.3 withKdl.launch

   Uruchamia algorytm do przeliczania pozycji robota z użyciem KDL oraz do wysyłania obliczonej pozycji do Rviz.
 
## 1.4 both.launch

   Uruchamia obie wersje algorytmu do przeliczania pozycji robota z użyciem KDL oraz do wysyłania obliczonych pozycji do Rviz.
 
# 2. Katalog src

## 2.1 dh_to_urdf.py

W tym pliku zostałą utworzona funkcja convert_to_urdf() na początku której zdefiniowane jest z jakiego pliku zostaną odczytane dane i do jakiego zostaną zapisane.
W dalszej kolejność zczytywane są dane (parametry DH robota) i na podstawie wzorów obliczona jest macierz przekształcenia jednorodnego:

            tz = translation_matrix((0, 0, d))  
            rz = rotation_matrix(theta, z_axis)    
            tx = translation_matrix((a, 0, 0))  
            rx = rotation_matrix(alpha, x_axis)

            dh_matrix = concatenate_matrices(tz, rz, tx, rx)  

Z niej można odczytać takie paramtry takie jak np. j_xyz oraz l_rpy, które w odpowiedniej formie zapisane są do plik urdf.yaml.

Na koniec programu dana funkcja jest wywoływana.

## 2.2 noKdl.py

W tym pliku przeliczana oraz wysyłana na topic jest pozycja ostatniego członu robota bez użycia KDL. Parametry sczytywane są z pliku dh.json a ograniczenia ruchu poszczególnych członów z pliku rest.json. Za pomocą poleceń:
          `tz = translation_matrix((0, 0, d))`
          `rz = rotation_matrix(data.position[2], zaxis)`
          `tx = translation_matrix((a, 0, 0))`
          `rx = rotation_matrix(al, xaxis)`
          `T3 = concatenate_matrices(rx, tx, rz, tz)`
obliczana jest pozycja poszczególnych członów.


# 3. Katalog rviz

## 3.1 display.rviz

Jest to plik, w którym znajdują się konfiguracyjne parametry Rviz.

# 4. Katalog yaml

## 4.1 dh.json

Jest to plik, z którego w programie dh_to_urdf.py zczytywane są parametry DH.

## 4.2 urdf.yaml

Jest to plik, do którego w programie dh_to_urdf.py zapisywane są przetworzone parametry DH.

## 4.3 param.yaml 

W tym pliku znajdują się pozostałe parametry robota (np. wielkość podstawy robota), które potem są wczytywane za pomocą xacro.

# 5. Katalog urdf

## 5.1 static.urdf.xacro

Jedną z pierwszych czynności jest odczytanie parametrów z plików yaml:

    <xacro:property name="props" value="${load_yaml('..//yaml/urdf.yaml')}"/>
    <xacro:property name="param" value="${load_yaml('..//yaml/param.yaml')}"/>

Poźniej następuje zdefiniowanie kolorów, członów oraz stawów.

Jeśli chodzi o człony, można zauważyć, że zdefiniowanie są jego wielkości (za pomocą parametrów zczytanych z plików yaml), koloru, oraz jego początku (ang. origin) opisanego w ten sposób, żeby łączył się on z kolejnym członem.

Natomiast w przypadku stawów każdy z nich ma opisane, który człon jest jego rodzicem oraz dzieckiem, wokół której osi się obraca oraz jego początek (ang.origin), aby było to zgodne z tabelą parametrów DH.

## 5.2 dynamic.urdf.xacro

Ten plik jest analogiczny do pliku static.urdf.xacro, z tą róźnicą, że jest tam zdefiniowany inny typ stawów. Mianowicie:

`  <joint name="joint2" type="continuous">`

W ten sposób umożliwione jest użytkownikowi za pomocą GUI sterowanie stawami.