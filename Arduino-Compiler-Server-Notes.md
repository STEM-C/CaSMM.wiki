Link to the original compile server - https://github.com/spaceneedle/Chromeduino
Link to our compile server - 
Link to our deployed compiler - http://104.248.62.207:3000/


How to use: 

Requests must be sent in the following format: 

{
	"board": "board_name",
	"sketch": "void setup(){} void loop(){}"
}

POST http://167.99.158.249:3000/compile


This will return a response with fields “success”, “hex”, and “stderr”. Hex is returned as a base64 encoded string.
