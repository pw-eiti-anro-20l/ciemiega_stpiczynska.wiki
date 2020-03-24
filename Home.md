Wiki - laboratorium pierwsze Jakub Ciemięga, Klaudia Stpiczyńska

Stworzyliśmy program do sterowania żółwiem za pomocą następujących klawiszy:
- w - ruch w przód
- s - ruch w tył
- a - ruch w lewo
- d - ruch w prawo

Jak uruchomić program:
1)Po sklonowaniu repozytorium w katalogu przestrzeni roboczej ROS-a należy skompilować plik za pomocą polecenia:
     catkin_make
2)W innym terminalu odpalić roscore
3)W terminalu z katalogiem przestrzeni roboczej ROS-a wpisać source ./devel/setup.bash
4)Program uruchamia się za pomocą polecenia:
     roslaunch lab1 launcher_lab1.launch

Opis plików źródłowych:

* Plik launcher_lab1.launch (znajdujący się w katalogu launch)

Treść:

**____`````<launch>`````____**

    **____`````<node pkg="turtlesim" name="sim" type="turtlesim_node"/>`````____**

    **____`````<node pkg="lab1" name="controller" type="turtle_controller.py">`````____**
        **____`````<param name="forward" value="w"/>`````____**
	**____`````<param name="backward" value="s"/>`````____**
    	**____`````<param name="left" value="a"/>`````____**
    	**____`````<param name="right" value="d"/>`````____**
    **____`````</node>`````____**

**____`````</launch>`````____**

Opis:
Pierwszy stworzony węzeł, o nazwie "sim", służy do wyświetlenia pliku z żółwiem, który ma się poruszać.
Drugi węzeł, o nazwie "controller", służy do kontrolowania ruchu żółwia. W tym węźle został również stworzony serwer parametrów do wczytywania klawiszy z klawiatury.

* Plik turtle_controller.py (znajdujący się w katalogu scripts):

Treść:

#!/usr/bin/env python

import rospy
import curses
from geometry_msgs.msg import Twist

def assign(key, controlKeys):
    newMsg = Twist()

    `if key == ord(controlKeys['forward']):`
        `newMsg.linear.x = 2`
    `elif key == ord(controlKeys['backward']):`
        `newMsg.linear.x = -2`
    `elif key == ord(controlKeys['left']):`
        `newMsg.angular.z = 2`
    `elif key == ord(controlKeys['right']):`
        `newMsg.angular.z = -2`
    
    `return newMsg`


`def controller():`
    `pub = rospy.Publisher('turtle1/cmd_vel', Twist, queue_size=10)`
    `rospy.init_node('controller', anonymous=True)`
    `rate = rospy.Rate(50) # 50hz`

    `stdcr = curses.initscr()`
    `stdcr.nodelay(1)`

    `controlKeys = rospy.get_param('controller')`

    `newMsg = Twist()`

    `while not rospy.is_shutdown():`
        `key = stdcr.getch()`
        `newMsg = assign(key, controlKeys)`
        `#rospy.loginfo(newMsg)`
        `pub.publish(newMsg)`
        `rate.sleep()`

`if __name__ == '__main__':`
    `try:`

        `controller()`
    `except rospy.ROSInterruptException:`
        `pass`

Opis:
W tym pliku został utworzone dwie funkcje. 

Pierwsza z nich assign(key, controlKeys) odpowiada za wczytanie z klawiatury klawisza i za pomocą serwera parametrów odczytanie jaką wiadomość dotyczącą trajektorii ruchu żółwia ma wysłać.

Druga controller() tworzy temat (topic) o nazwie "turtle1/cmd_vel" do komunikacji pomiędzy dwoma stworzonymi węzłami. W tej funkcji, za pomocą odwołania się do funkcji assign() zczytywany jest z klawiatury klawisz, za pomocą tematu przesyłana jest wiadomość do węzła "sim" i ruch żółwia jest wykonywany.

Opis struktury systemu wraz z użytymi mechanizmami komunikacji:

Strukturę systemu opisuje graf wywołany komendą:
rosrun rqt_graph rqt_graph

![](https://github.com/klaudiii/images/blob/master/grafROS1.JPG)



***



