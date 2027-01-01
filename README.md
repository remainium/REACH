# REACH
REACH is a 3 degree of freedom robot arm made on the basis of a wrist section, driven with BLDC 360Kv pancake motors, controlled by an ESP32 using FOC controllers (Odrive or derived controllers), on a 24v AC to DC power supply, using a belt based reduction and a SPI based encoder

# Specifics
REACH is made up of two actuator designs that contribute to three joints. both of them are driven by gt2 belts and a 64 teeth pulley and a smaller 16 teeth pulley, the same foc controllers and encoders and controlled in bus by an esp32.

the arm itself follows a pitch-roll-pitch or z-y-z axies design in which the latter actuator is oriented perpendicularly to the former, and is nearly spherical in nature, similar to camera gimbals.

the first two joints use actuator 1, while the last uses actuator 2, both use the same pulleys and belts just in diffent configuations

the entire wrist weighs around 1 to 1.5 kilograms 

<img width="1920" height="1080" alt="Screenshot (11)" src="https://github.com/user-attachments/assets/a3aff5de-e353-49d4-8688-93ba863f16ea" />

# Actuator 1
the first actuator uses a folded (or "S-shaped" / coaxial-return) two-stage parallel-axis reduction layout in which the second stage is directly above the first.
the belt used is a 200mm gt timing belt, the pulleys used are 64 teeth and 16 teeth which in two stages create a 16:1 reduction ratio
the input torque is 0.1Nm which means the output is roughly 1.6Nm not accounting for transmission losses
the actuator is roughly 12 cm long, 6 cm wide and 6 cm tall and weighs around 350 grams or 0.35 kg

- parts
- 608 ball bearings (2)
- 360 kv bldc
- foc controller
- spi encoder
- 6809 bb
- printed parts
- heat inserts (4)
- 6mm gt2 belts (2)
- m3 nuts (20)
- m3 bolts varying length (25)


assembly (check wrist assembly S3 after reading this before starting assembly)
- print out all the parts and gat together all the materials
- print the base plate out and slide in four bolts, then slide on the encoder and bolt on the bldc motor
- bolt on the 16 teeth shaft for the motor
- then press fit a bearing into the base plate
- slide on the large two stage pulley into the bearing, with the cone side
- use a belt to connect them
- leave this entire assembly for now
- take the large upper shell and press fit the bearings into their respective holes
- put heat inserts into the output shaft pulley and press fit it into the large ball bearing
- attach the foc to the outer side of the large shell
- then slowly with the belt in between, attach the large upper shell to the previously assembly bottom plate in such a way that the second stage belt is strapped on and the second stage pulley slides into the second upper smaller ball bearing
- bolt these two pieces together with bolts and nuts
- then bolt on the two side plates if everything is correctly placed (they are for maintaience, ease of printing and cooling)

<img width="1920" height="1080" alt="Screenshot (18)" src="https://github.com/user-attachments/assets/d774b392-ca20-4df0-8039-62827721a413" />

  

  do this twice to get both the actuators


  # Actuator 2
  the second actuator is only used once for the final joint, it is made so as its torque requirements are much smaller and it reduces the weight of a two stage, two ball bearings as well as a belt
it uses one belt and produces a 4:1 reduction with an output of 0.4Nm
it weighs roughly 200-250 grams or 0.2-0.25kg and is 12cm long 5 cm tall and 6 cm wide

- parts
- 360 kv bldc
- foc controller
- spi encoder
- 6809 bb
- printed parts
- heat inserts (4)
- 6mm gt2 belt
- m3 nuts (20)
- m3 bolts varying length (25)


assembly
- print out all the parts and gat together all the materials
- print the base plate out and slide in four bolts, then slide on the encoder and bolt on the bldc motor
- bolt on the 16 teeth shaft for the motor
- leave this entire assembly for now
- take the large upper shell and press fit the bearing into the hole
- put heat inserts into the output shaft pulley and press fit it into the bearing
- attach the foc to the outer side of the large shell
- then slowly with the belt in between them attach the large shell to the base plate
- bolt these two pieces together with bolts and nuts
- make sure the bolts on the pannels have their heads inside so you can screw the nuts on
- then bolt on the two side plates if everything is correctly placed (they are for maintaience, ease of printing and cooling)

<img width="1920" height="1080" alt="Screenshot (19)" src="https://github.com/user-attachments/assets/0fbb0de9-dd63-4b02-9fe6-ce98156896b6" />



# Wrist assembly

now that you have your three actuators
print out -
- the large L shape connector
- the base
- the final u shaped connector

parts
- 8 m3 bolts

# assembly
you may have noticed that there are four extra bolts (plus one or two) with each actuator
those are for the final output shaft incase you need to connect anything
bear in mind you will need larger bolts for these sections and may need to open some of the actuators up slighty, use the acess pannels where possible
still m3

S1 - connect the base to the first actuator (1) where the base plate of the actuator is (you will have to take out the nuts of the first base plate)

S2 - then connect the large l shaped racket from the side with 5 holes to the output of the first actuator

S3 - connect the second actuator to the end of this bracket ( you will have to take out the encoder and bldc bolts for this, you can also assembly this with the bracket first)

S4 - connect the bottom of the U shaped bracket to the second actuator

S5 - connect the last actuator to the u shaped sides with nuts and bolts, (you will have to open a side pannel for this)

and the robot arm should be assembled.

# Electronics and wiring

reach takes in power from a LRS-350N2-24 module directly from a socket and converts it to 24v which goes to the three foc controllers and goes through a step down buck converter and then powers the esp32. the foc connect to the spi based encoders (AS5047P), the foc also powers them. all of the foc connect via CAN bus to the esp32.

<img width="3600" height="2750" alt="ae5c4ff5-50a7-4eb4-a4b0-ec912fa57cd0" src="https://github.com/user-attachments/assets/cca7aebf-2334-4ed9-afbd-3447ede14a30" />

