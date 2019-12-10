# SPRINT 1

## **CONVEYOR BELT**

## 3D MODEL


![](https://github.com/C-Division-2019-2020-Odd/Repo-15/blob/master/Screenshot%20(16).png)

## CIRCUIT DIAGRAM
![](https://github.com/C-Division-2019-2020-Odd/Repo-15/blob/master/Screenshot%20(13).png)

## PROGRAM

void setup() {

  Serial.begin(9600);

  pinMode(7,OUTPUT);

  pinMode(8,OUTPUT);

}

void loop() {

   char Serial_data=Serial.read();

    Serial.println(Serial_data);

    if(Serial_data=='1')

    {

      digitalWrite(7,HIGH);

      digitalWrite(8,LOW); 

    }

    if(Serial_data=='2')

    {

      digitalWrite(7,HIGH);

      digitalWrite(8,HIGH);     

    }



# SPRINT 2

## **CAPPING SECTION**

![](https://github.com/C-Division-2019-2020-Odd/Repo-15/blob/master/Screenshot%20(18).png)


## PROGRAM

void setup() {

  Serial.begin(9600);

  pinMode(9,OUTPUT);

  pinMode(10,OUTPUT);

pinMode(11,OUTPUT);

pinMode(12,OUTPUT);

}

void loop() {

   char Serial_data=Serial.read();

    Serial.println(Serial_data);

    if(Serial_data=='5')

    {

      digitalWrite(7,HIGH);

      digitalWrite(8,LOW); 

    }

    if(Serial_data=='6')

    {

      digitalWrite(9,LOW);

      digitalWrite(10,HIGH);     

    }

if(Serial_data=='7')

    {

      digitalWrite(9,HIGH);

      digitalWrite(10,HIGH);     

    }

if(Serial_data=='8')

    {

      digitalWrite(11,HIGH);

      digitalWrite(12,LOW);     

    }

if(Serial_data=='9')

    {

      digitalWrite(11,HIGH);

      digitalWrite(12,HIGH);     

    }

 
## 3D MODEL


## CIRCUIT DIAGRAM

![](https://github.com/C-Division-2019-2020-Odd/Repo-15/blob/master/Screenshot%20(10).png)

# SPRINT 3

## **CAP STORAGE**

![](https://github.com/C-Division-2019-2020-Odd/Repo-15/blob/master/Screenshot%20(20).png)

## CIRCUIT DIAGRAM
![](https://github.com/C-Division-2019-2020-Odd/Repo-15/blob/master/Screenshot%20(14).png)

## PROGRAM

#include <Servo.h>

Servo myservo; 

int pos=0;

void setup() {

  myservo.attach(6);

}

void loop() {

   if(Serial_data=='3')

{

  Serial.println(Serial_data);

  myservo.write(0);//servo on

  delay(15);

  myservo.write(90);

}

 if(Serial_data=='4')

{

  Serial.println(Serial_data);

  myservo.write(0);//servo off

  delay(15);

  myservo.write(0);

}

}

## Flow Chart

![](https://github.com/C-Division-2019-2020-Odd/Repo-15/blob/master/FUN%20TREE.jpg)

## BILL OF MATERIALS
![](https://github.com/C-Division-2019-2020-Odd/Repo-15/blob/master/IMG-20191210-WA0000.jpg)

## FINAL PRODUCT
 
![](https://github.com/C-Division-2019-2020-Odd/Repo-15/blob/master/Screenshot_2019-12-10-09-45-28-12.png)