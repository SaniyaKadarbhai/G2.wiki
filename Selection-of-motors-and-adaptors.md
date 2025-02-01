# MOTOR CALCULATION
## Torque calculation

   volume  of  bars


    2*(8*1.7*0.5)+4*1.7*0.5 

    = 18 cm^3

   mass = Density * volume

        =  1.19 * 18
  
         = 21.56 gram

   Total mass = mass of bars + mass of Lclamp

              =  21.56 + 100

              = 0.12146 kg

   Force =  mass * u * g

         =  0.12146 * 9.81 * 0.85

         =   1.012960 N

   Torque = F * r

          = 1.012960 *3.4

          =  3.444 Kg-cm

      


            
    

   for this calculation we requried 60 rpm motor.
   We required 3 dc motors.

# Adapter calculation
## Components:
  1. Arduino -5 volt*0.5A=2.5W

  2.Sensor-5 volt*0.05A=0.25W

  3.LCD display-5 volt*0.02A=0.1W

  5.For DC motor: 12volt adapter,2A

  current rating=300mA*number of DC motor 

                 300*3=600mA

                       =0.9A

   =0.9*1.5(FOS)=1.35A

### Total power requirement

=2.5W+0.25W+0.1W

=2.85W*1.5(FOS)

=4.2755W

Since DC motor operates at 12V and current requirement is 0.9A, we choose an adaptor of 5V,1A.

