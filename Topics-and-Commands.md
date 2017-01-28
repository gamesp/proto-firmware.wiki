# Topics

* _/gamesp/_ : root topic
* _/gamesp/protoXXXXESP8266/_ : identification, _"XXXX"_ is different for each robots, for example _"Alfa"_, _"Beta"_, etc. 
* _/gamesp/protoXXXXESP8266/state_ (publish by robot): message 'ON' the robot is online, 'OFF' it's offline
* _/gamesp/protoXXXXESP8266/commands_ (subscribe by robot): string message with uppercase letters (for ex. "FFRFFLB"). The commands to execute the robot. This message is published by the online platform or mobile app.
* _/gamesp/protoXXXXESP8266/executing_ (publish by robot): message with the command that the robot is running

The format of the topic executing is JSON. Four keys-value:

1. Mov: Command, see below

2. X: Coordenate X (integer) at the board

3. Y: Coordenate Y (integer) at the board

4. Compass: Cardinal point pointing the fornt of robot. Values N(orth), S(outh), E(ast), W(est).


# Commands

Letters upcase
* "F" : forward, go forward. Published message "F"
* "R" : right, turn right. Published message "R"
* "L" : left, turn left. Published message "L"
* "B" : back, go back. Published message "B"
* "S" : Sleep/Stop the robot. Published message "S"
