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

# BOM

# Three-motor FOC build: Bill of Materials

| # | Material | Qty | Unit (INR) | Unit (USD) | Total (INR) | Total (USD) | Link |
|--:|---|--:|--:|--:|--:|--:|---|
| 1 | ESP32 38-pin development board | 1 | 800 | 8.55 | 800 | 8.55 | [Buy](https://robu.in/product/smartelex-esp32-38pin-development-kit-wifibluetooth-ultra-low-power-consumption-dual-core-1-pcs/) |
| 2 | SN65HVD230 CAN transceiver module | 1 | 300 | 3.21 | 300 | 3.21 | [Buy](https://www.google.com/aclk?sa=L&ai=DChsSEwiOio6rsYKZAxVSrGYCHdQbKBoYACICCAEQARoCc20&co=1&ase=2&gclid=Cj0KCQiA3eLZBhCOARIsALiLcIdwJyYDzPf89kdtK63YCQqfB6dySFIpebWgva4hn0Kik04_ToXQan8aAnFEEALw_wcB&cid=CAAS9gHkaBnZajQ4O4cnU1Rn7LYbIEM_7t2C2tQe_H_Ce6tjKYlMnNCxeH-4k-8iuhgDduqTz4H_zBRvc9S3AvR2QGLTQRxDBzkAJDRoTkBqgMmIaqsbfJ6ejVjjwhS8jVi6j2fMW9k1BDTxRtdchxTekp32Ut6pnWRqcVe_qRF-6Pcf74ml1TXMPrYwXd0axrfoOMdVdipQYJqCJ4_B8vw_jEWl9ORxPbJDE-zI2g2E6sDYo00-PjUBnlMQDm9UvfnGcLDoksy_DxU8uABiDRmdIvx4ydpv1uFsQtLS-6OX4bSlAYYqhmtVt4P1pcBk829AkD7Qic8RXCQ&cce=2&category=acrcp_v1_32&sig=AOD64_3O_y4xPCBM8b-TmF4fr4gPUCCLmg&ctype=5&q=&nis=4&ved=2ahUKEwi81IursYKZAxWsd2wGHdCXKbcQ9aACKAB6BAgPEBU&adurl=) |
| 3 | 608 ball bearing | 4 | 150 | 1.60 | 600 | 6.41 | [Buy](https://share.google/074VI2MHL3z4VTTrL) |
| 4 | 360 KV BLDC motor | 3 | 1,500 | 16.03 | 4,500 | 48.10 | [Buy](https://share.google/svEEVzwhRD9qLfS2i) |
| 5 | FOC motor controller (ODESC V4.2) | 3 | 3,500 | 37.41 | 10,500 | 112.23 | [Buy](https://share.google/0aDQe1wKfB5Wvunfa) |
| 6 | AS5047P magnetic encoder (SPI) | 3 | 2,000 | 21.38 | 6,000 | 64.13 | [Buy](https://www.google.com/search?q=Magnetic%20Encoder%2C%20AS5047P%20Encoder%2C%20High%20Accuracy%20Module%2C%20Brushless%20Motor%20Sensor%2C%20for%20BLDC%20Motors%2C%20for%20Drone%20Applications%2C%20with%20Diametrical%20Magnet%2C&ibp=oshop&hl=en&gl=in&udm=28&prds=pvcb%3A3%2Cpvo%3A25&eprds=AUrgUwrFUYtr-x6r_JgCl7BUDpvK1gxmid1e8CDs1PmJT7o0o99_mLoh3JV1IF-t4A8cbmtluoETEj4lFK89TPHjV0riL0bxbrRuOTuMvXkg7RfPL75Lii4Cwye1XghSeJcC-5VQVUVth_zaz15gHnFDAQflVGHHHB3wz9pGiE6er2StU5pWO7MXkQPCKyvcedGqL_rl39nQJkcFX36svWStnXSC1wFLFs92KnrPmw&pvorigin=25&shem=epsd1%2Cesd2e%2Cpvflt%2Crimspwouoe%2Csdpie&shndl=37&shmd=H4sIAAAAAAAA_7XOv07DMBAGcJWxS5dOTJ6YQtMhFWqkCrkNShGEfwEJGBDGPhyriW3si6Cbn4FH5EmwlIEnYDv9vrtPN_45GH-PKiY1oOLkTHMjwCWE1ot5dnLzB1slG0I57x3je1IZ0beQkLXrfdOC91HQOFKD9iZuv8d5fVlsBvYDFM5oINTaVnGGyujonwobUijWAbqoLRleSQ5fGkTr8zQFzd3eIohjfNPzmfQYb_mMmy5VHZPgTz9WMcnplViWvBbn7npzv3i2WmQi216Ud7vuodktb6sSnC6eKMojv8ryf-5_DJPXMP0KkzAK019t7UZMZQEAAA&shmds=v1_Ac3VAoyumrXjOc6XfApjbX61z05JOBui_8aLIIKcWqEBsw_eyQ&source=sh%2Fx%2Fprdct%2Fhdr%2Fm1%2F1&kgs=2eb94bc1f98c46cd) |
| 7 | 6809 ball bearing | 3 | 800 | 8.55 | 2,400 | 25.65 | [Buy](https://share.google/UJiSxs1bOxLklllys) |
| 8 | 6 mm GT2 belt | 5 | 60 | 0.64 | 300 | 3.21 | [Buy](https://www.google.com/aclk?sa=L&ai=DChsSEwiPlrXhsoKZAxU5mWYCHRggKkAYACICCAEQARoCc20&co=1&ase=2&gclid=Cj0KCQiA3eLZBhCOARIsALiLcIeEA_cV0ZzgKQG2QRsMMAXshLSIi18wOciDKpgMqyuMO0bj4Q0jLL4aAksiEALw_wcB&cid=CAAS9gHkaH60tRVx_VEZwyWbMwZqSDBesJEdm2GlIajWzRBVMNfw0SjSibtjuK7EW04rnIk4atjg673nWIggdOxRYkw1JddtQGs5nMuml_N2kHIWlb5eek571a2usagy0qReEs77NUXMMwlA_BfDjOIu1OCyS4dWSl8QMCp4v6dr-5AgURGstLOMay-H1-gPYkSP91bHssJ8gCo85Kb4UYvaBg_HEdhJ-CiWJmYtfuHhcuW9c40G4nZuXCDPB_oQXZhmSCRfcNk75Yl5-BZmqi-kNVhBOTg6aViR9OSs0oXEcMWk6sJsS7WhgQMx6lkZ-hVttDEFiXIZ3Ws&cce=2&category=acrcp_v1_32&sig=AOD64_0nQq4CHJSFJPN145flszN66xcuyQ&ctype=5&q=&nis=4&ved=2ahUKEwi97bLhsoKZAxViyjgGHbheKVkQ9aACKAB6BAgMEBQ&adurl=) |
| 9 | LM2596 step-down (buck) converter | 1 | 200 | 2.14 | 200 | 2.14 | [Buy](https://www.google.com/aclk?sa=L&ai=DChsSEwiztZTzsoKZAxWCi2YCHS63I3wYACICCAEQChoCc20&co=1&ase=2&gclid=Cj0KCQiA3eLZBhCOARIsALiLcIeTKHeJwbzMRivkdezjmPh4QIc9iUbL2WfyZET9T1Jt-4DJyYSrGToaAhmAEALw_wcB&cid=CAAS9gHkaJLHSxw2b8YoCP0xCyhpJ6iTKPvFWORIOT-hX_dFDzgi0R5e4hlGDVz4ZIyQ29slOetrMsCupdx7fREGP5Qlf2Pt1N1bH95O6CqQc47M2LySg9D85ml3i-pQ3fzEjue_YBnljVV6NyeQQwzUTWM6DyqOmzf0rvtri6v0sqge_oLbm7PnR_HJgqGAuNScV4wmcBcNzultTwMbJsKoe1sOLVeTG8bh-llaI8f-IDHQNrnwjy8VOPtV8CAQBu2gfKJIVrLnBw6g3ArI9b8N0mx9EqrPR26xuwzgGxgp8rY5-ddl7gU6Dlq3HF95crANUZJLkbgi2RE&cce=2&category=acrcp_v1_32&sig=AOD64_28oduwMBV_QCZsDmadhgctfSlSYA&ctype=5&q=&nis=4&ved=2ahUKEwixhJLzsoKZAxX9zDgGHZzHNccQ9aACKAB6BQgQEIAB&adurl=) |
| 10 | Mean Well LRS-350N2-24 power supply | 1 | 2,500 | 26.72 | 2,500 | 26.72 | [Buy](https://www.google.com/aclk?sa=L&ai=DChsSEwiwqaLJs4KZAxWnmmYCHVeBD0IYACICCAEQARoCc20&co=1&ase=2&gclid=Cj0KCQiA3eLZBhCOARIsALiLcIcDjrMdQz-8sGs4j7UDPEJGi6YKaLUA5nTh8LETuXRpQupPdL4rGX8aAuisEALw_wcB&cid=CAAS9gHkaDFANsDZrfzseAXH4vu5xPSj0FQZDpliKyPAj70cCV06cwJJPd1g7sOoO1kBtvIS9yk0pMRvG9t1IHZPbDpdkfbZ_6RFzNuP5P6HiXCXibs5g-qIMVAI0HyTgT5jx6fCMuqTloQ95wcyr5Ejs7w0lnY9oYRqAKNGCLYDYwCn7IT5JS4yBGNksZ8X78Sz8oZfsTXc-juTtRl4JV05a0ksFwvw4xnU0oSFFFvMmnUCRKp9QQ7fplfpoJHBH1OCleulVVwgXvkS7_BY9DrReuUbSYvTU5LFrscIoa7ucRXGgNh2PGOb_fZyPnBt0O6ALGW3ZZKqdEM&cce=2&category=acrcp_v1_32&sig=AOD64_188OgnxJirG2DDr_zw768AKzXRCw&ctype=5&q=&nis=4&ved=2ahUKEwj94J_Js4KZAxVES2cHHR7QGz0Q5bgDKAB6BAgNEAk&adurl=) |
| | **Total** | | | | **28,100** | **300.34** | |

Prices are per piece as listed. Converted at ₹93.56 = US$1 (close on 1 January 2027). The total excludes shipping, pulleys, wiring and other extras.


# Why
this robot is part of a larger robot arm and my pursuit of robotics and mechanical engineering
it had always been my dream to one day have a 3d printer and motors and FOCs and its a dream come true now that i have them and i am able to actually do something with it
i hope anyone building this also feels the love i have of engineering and finds joy in doing so regardless of hardships.
