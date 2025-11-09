int water; 

void setup() {
  pinMode(3, OUTPUT);   // output pin for relay board
  pinMode(6, INPUT);    // input pin coming from soil sensor
}

void loop() { 
  water = digitalRead(6);  // read the signal from the soil sensor

  if (water == HIGH) {     
    digitalWrite(3, LOW);   // cut the relay (stop pump)
  } else {
    digitalWrite(3, HIGH);  // continue water supply
  }

  delay(400);  // fixed hidden character issue
}
