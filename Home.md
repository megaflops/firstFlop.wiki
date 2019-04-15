# With this project one can control switches,lights & fans in a home and know the status of the same.


with this Alexa skill (alexaskill folder) one can make switches, lights fans on and off with voice command, 
skill name is "**my control**"
This requires a proprietary gateway at home connected to alexa cloud, and all switches lights fans are connected to gateway wirelessly.
one require to have proprietary hardware board acting as switches with this skill, h/w switches are relay or SCR based

# **Example of alexa utterances.**
## ask my control to turn on bed room tube light
## ask my control to turn on room one light two
## ask my control to turn off tube light in guest room
## ask my control to turn off bed room fan
## ask my control for status of bed room tube light
## ask my control for status of bed room led light
## ask my control for status of room one light two

basically each room has a given ID (1,2......) 
i.e bed room has assigned ID as 1, living room has assigned ID as 2 etc, similarly each light and fan in a room also has a assigned ID.
user can call with these ID (one, two, three, etc) or with given names (i.e "guest room" "bed room" "living room" "children room" etc or "tube light" "led light" "night lamp" "table fan" "ceiling fan" etc).

**Requirements**
This requires a proprietary gateway at home connected to alexa cloud, 
and all switches lights fans are connected to gateway wirelessly.
one also require to have proprietary hardware board acting as switch with this skill.
