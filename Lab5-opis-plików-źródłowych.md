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

## ocmd.py

Plik, w którym obliczana jest trajektoria, aby końcówka robota poruszała się po elipsie. Obliczane jest to za pomocą wzorów:

        x = x0 + ax * cos(th)
        y = y0 + ay * sin(th)
        z = z0 + az * sin(th)

## ocmd_rect.py

Plik, w którym obliczana jest trajektoria, aby końcówka robota poruszała się po prostokącie. Obliczane jest to za pomocą wzorów:

        if x < xLast and round(y, 2) == y0:
            x = x + ax
        elif round(x, 2) == xLast and y < yLast:
            y = y + ay
            z = z + az
        elif x > x0 and round(y, 2) >= yLast:
            x = x - ax
        elif round(x, 2) == x0 and y > y0:
            y = y - ay
            z = z - az

# Katalog launch

##  inverted_kin.launch
Plik ten uruchamia Rviz-a i węzeł obliczający kinematykę odwrotną.

##  circle.launch

Plik ten uruchamia Rviz-a i trajektorię, w której końcówka robota porusza się po elipsie.

##  rectangle.launch

Plik ten uruchamia Rviz-a i trajektorię, w której końcówka robota porusza się po prostokącie.