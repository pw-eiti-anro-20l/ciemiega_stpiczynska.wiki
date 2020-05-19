# Katalog src

## inverted_kin.py

W tym pliku obliczana jest odwrotna kinematyka dla robota oraz jego pozycja przekazywana jest do Rviz-a. Na początku dokonywane jest podstawienie:

    x = data.pose.position.x
    y = data.pose.position.y
    z = data.pose.position.z

Po czym następuje wyliczenie kinematyki odwrotnej, która na koniec jest zapisywana w formę, którą można wykorzystać do poruszania robotem:

    jointState = JointState()
    jointState.header = Header()
    jointState.header.stamp = rospy.Time.now()
    jointState.name = ['base_link_to_link1', 'joint2', 'joint3']
    jointState.position = theta
    jointState.velocity = []
    jointState.effort = []

# Katalog launch

## inverted_kin.launch

Plik ten uruchamia Rviz-a i węzeł obliczający kinematykę odwrotną.