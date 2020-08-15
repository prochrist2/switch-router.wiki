<br>config
<br>feature lacp
<br>
<br>
<br>interface port-channel999
<br>  description ##### inter-link #####
<br>  switchport
<br>  switchport mode trunk
<br>  spanning-tree port type network 
<br>  exit
<br>
<br>interface eth1/8-9
<br>  description ##### inter-link #####
<br>  switchport
<br>  switchport mode trunk
<br>  switchport trunk allowed vlan 10,20,30,40,50,60,99
<br>  channel-group 999 mode active
<br>  end
