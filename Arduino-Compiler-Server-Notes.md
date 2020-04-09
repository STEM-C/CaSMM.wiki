Link to the original compile server - https://github.com/spaceneedle/Chromeduino <br>
Link to our compile server - <br>
Link to our deployed compiler - http://104.248.62.207:3000/ <br>


<br>
Requests must be sent in the following format: 

{ <br>
	"board": "board_name", <br>
	"sketch": "void setup(){} void loop(){}" <br>
} <br>

POST http://174.138.32.52:3000/compile


This will return a response with fields “success”, “hex”, and “stderr”. Hex is returned as a base64 encoded string.
