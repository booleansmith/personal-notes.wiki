1. Start vnc server

````
ssh montrose
vncserver -localhost
````

2. Configure ssh tunnel
````
ssh -L 59000:localhost:5901 -C -N -l jason montrose
````

3. Connect to server with ripple
````
Host: 127.0.0.1
Port: 59000
````