#**5.1 MOTOR SIZING**

We know that, T= F * r, where:

T= Load Torque
r= distance between motor and dial's center = 0.5cm
F= force
Also, F= μ * m * g, where:

μ= coefficient of friction
m= Total mass or load
g= acceleration due to gravity
We will find mass by volumetric analysis.

Loads in our course project:

1 * Dial(Hollow, made of acrylic sheet)

1 * 16 toothed gear(made of acrylic sheet)

1 * 8 toothed gear(made of acrylic sheet)

2 * shaft(made of aluminum)

(i) Dial (Hollow)

Inner height(h1) = 40mm

Inner radius(r1) = 50mm

Outer height(r2) = 46mm

Outer radius(h2) = 5mm

Volume = pi*((r1)^2 * h1-(r2)^2 * h2) = 352.11cc

mass =  352.11* 1.18 g/cc (density of acrylic sheets) =  .415kg
M1=.415kg

(ii) Gears

V1 = .746 cc (16 toothed gear)

V2 = 3.44 cc (8 toothed gear)

M2 = (V1 + V2) * 1.18 g/cc(density of acrylic sheet) = 0.004 kg

(iii) Shaft

(1)shaft

Radius(r) = 1cm

Length(l) = 18cm

Volume = pi * l * (r)^2 = 14.137 cc

(2)shaft

Radius(r) = 6mm

Length(l) = 50mm

Volume = pi * l * (r)^2 = 1.413cc

mass(1) = 14.137 * 2.7g/cc(density of aluminum) = 0.0523 kg

mass(2) = 1.413 * 2.7g/cc(density of aluminium) = 0.0381 kg

Therefore total mass, M = M1(dial) + M2(gears) + M3(shaft) = .509 kg

Thus, F = 0.61 * 0.509 * g = (0.3054 * g) kg

Torque = (0.3054 * g * 0.5)/g = 0.1527 kg-cm

For this magnitude of torque requirement, we can use stepper motor - 

#**5.2 ****BATTERY SIZING**

|Sl.no|Components|Current|Voltage|
|---|---|---|---|
|1|Stepper motor|-|-|
|2|Buzzer|10 mA|3V|
|3|LED's|30*4 mA|3.5V|
|4|Arduino Mega 2560 |100 mA|5V|
|5|Numeric keypad(4X4)|100 mA|3V|

Total required current= 330mA*1.2(safety factor) = 

Required adaptor  of size =