int trigpin=6;
int echopin=7;

void setup() 
{
  pinMode(2,OUTPUT);//right motor
  pinMode(3,OUTPUT);
  pinMode(4,OUTPUT);//left motor
  pinMode(5,OUTPUT);
  pinMode(trigpin,OUTPUT);//ultrsonic sensor
  pinMode(echopin,INPUT);
  pinMode(8,OUTPUT);//mechanism
  pinMode(9,OUTPUT);
  pinMode(12,OUTPUT);//pump motor
  pinMode(11,OUTPUT);
  Serial1.begin(9600);
  Serial.begin(9600);
}

void loop() 
{
  char data;
  data=Serial1.read();  //to recieve message from bluetooth module

  long duration, dist;

  digitalWrite(trigpin,LOW);
  delayMicroseconds(3);
  digitalWrite(trigpin,HIGH);
  delayMicroseconds(10);
  digitalWrite(trigpin,LOW);
  
  duration=pulseIn(echopin,HIGH);
  dist = duration / 29 / 2;  // convert ms to cm
  
  Serial.print(dist);
  Serial.print("dist");
  delay(100);

  if(dist<=6)
  {
    digitalWrite(2,LOW);  //stop all the motor if obstacle is present
    digitalWrite(3,LOW);
    digitalWrite(4,LOW);
    digitalWrite(5,LOW);
    digitalWrite(8,LOW);
    digitalWrite(9,LOW);
    digitalWrite(12,LOW);
    digitalWrite(11,LOW);
  }

  else
  {
    if(data=='P')//pump on
    {
      digitalWrite(12,LOW);//pump is on and water will flow but no movement in model takes place
      digitalWrite(11,HIGH);
      digitalWrite(8,LOW);//mechanisms starts
      digitalWrite(9,HIGH);
    }

    else if(data=='O')//pump off
    {
      digitalWrite(12,LOW);//pump is off and water will stop flow but no movement in model takes place
      digitalWrite(11,LOW);
      digitalWrite(8,LOW);//mechanism stops
      digitalWrite(9,LOW);
    }

    else if(data=='F')// to move model forward and brushes start rotating
    {
      digitalWrite(2,HIGH);
      digitalWrite(3,LOW);
      digitalWrite(4,HIGH);
      digitalWrite(5,LOW);
      digitalWrite(8,LOW);//mechanism on
      digitalWrite(9,HIGH);
    }

    else if(data=='B')//to move backward
    {
      digitalWrite(2,LOW);
      digitalWrite(3,HIGH);
      digitalWrite(4,LOW);
      digitalWrite(5,HIGH);
      digitalWrite(8,LOW);//mechanism on
      digitalWrite(9,HIGH);
    }

    else if(data=='R')
    {
      digitalWrite(2,LOW);//right motor stop
      digitalWrite(3,LOW);
      digitalWrite(4,HIGH);//left motor start
      digitalWrite(5,LOW);
      digitalWrite(8,LOW);//mechanism on
      digitalWrite(9,HIGH);
    }

    else if(data=='L')
    {
      digitalWrite(2,HIGH);//right motor start
      digitalWrite(3,LOW);
      digitalWrite(4,LOW);//left motor stop
      digitalWrite(5,LOW);
      digitalWrite(8,LOW);//mechanism on
      digitalWrite(9,HIGH); 
    }

    else if(data=='S')
    {
      digitalWrite(2,LOW);//right motor stop
      digitalWrite(3,LOW);
      digitalWrite(4,LOW);//left motor stop
      digitalWrite(5,LOW);
      digitalWrite(8,LOW);//mechanism off
      digitalWrite(9,LOW);
      digitalWrite(12,LOW); //PUMP OFF
      digitalWrite(11,LOW);
    }
  }
}