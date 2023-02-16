# MOTOR AND ADAPTOR SIZING
## 1.FOR SELECTION OF DC MOTOR
Density of Acrylic Sheet=1.17gm/cm^3

Mass of the Blade=100gm

Thickness of the Acrylic Sheet=0.5cm

Mass of 2 wheels=250*2=500gm=0.5kg

Total Volume of Acrylic Sheet=1574cm^3

Total Mass of Acrylic Sheet=1.81kg+0.3kg=2.11kg

For 1DC motor with blade,the mass is=0.35kg

L=Mass of total Acrylic Sheet+Mass of 2 DC Motors+1 DC motor with blade

L=2.11kg+0.5kg+0.35kg=2.96kg

Total mass of model=2.96kg

Dividing the load tension on each motor:

L(sm)=L/2=2.96/2=1.48kg

Torque(T)=Force(F)*Distance from the pivot point(D)

Force(F)=Mass(M)*µ

F=1.48kg*0.35=0.518N

T=0.518N*3.5cm=1.813kg-cm

T=1.813*1.5=2.7195kg-m...approx 3.0kg-m

Therefore the torque calculated for the motors attached to the wheels is approximately 3.0kg-m,so the speed of the motor to be used should be 60RPM

T=FR; R=Radius of the wheel=3.5cm

F=M*µ

=0.35*0.7=0.245N

T=0.245*3.5=0.8575kg-cm

Therefore the torque calculated for the motors attached to the blade is 0.8575kg-cm,so the speed of the motor to be used should be 500RPM.

## FOR SELECTION OF ADAPTOR
1. The Arduino requires a current of 600mA
2. The IR sensor requires a current of 200mA
Therefore both together need a current a of 800mA(approx..0.8A..1A) and 5V to operate.

1. Motors: 

300mA*2=600mA

2.Motor for Blade:

300mA*1=300mA

Total current required=900mA=0.9A(approx 1A)

Therefore the adaptor needs approximately a current of 1A and 12V to operate.


