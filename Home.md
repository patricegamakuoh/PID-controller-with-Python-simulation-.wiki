**Vehicle Dynamics**

Base on a self-driving requested for a speed controller for their new model of electric autonomous vehicles. Unlike standard cruise control systems, this speed controller must manage transitions between all velocities ranging from 0 to 25 m/s (56 mph or 90 km/hr).

![](https://d2vlcm61l7u1fs.cloudfront.net/media%2F6f3%2F6f361971-b3fe-42c6-b939-7b440354f0f6%2FphpucpNN8.png)

The speed controller changes a gas pedal (%) input that adjusts the electrical current to the motor, creates a torque on the drive train, applies forward thrust from wheel contact on the road, and changes the velocity of the vehicle. Regenerative braking is part of this application by allowing the gas pedal to go from -50% to 100%. Decreases in velocity are also due to resistive forces. Negative velocities (backward driving) is highly undesirable.

**Momentum Balance**

A momentum balance is the accumulation of momentum for a control volume equal to the sum of forces F acting on the automobile.

![](https://private.codecogs.com/gif.latex?%5Cfrac%7Bd%28m%5C%2Cv%29%7D%7Bdt%7D%20%3D%20%5Csum%20F)

with m as the mass in the vehicle and passengers and v as the velocity of the automobile. Assuming the constant mass of the vehicle, a constant drag coefficient, Cd, and a linear gain between gas pedal position and force, the momentum balance becomes

![](https://private.codecogs.com/gif.latex?m%5Cfrac%7Bdv%28t%29%7D%7Bdt%7D%20%3D%20F_p%20u%28t%29%20-%20%5Cfrac%7B1%7D%7B2%7D%20%5Crho%20%5C%2C%20A%20%5C%2C%20C_d%20v%28t%29%5E2)

with u(t) as gas pedal position (%pedal), v(t) as velocity (m/s), m as the mass of the vehicle (500 kg) plus the mass of the passengers and cargo (200 kg), Cd as the drag coefficient (0.24), \rho as the air density (1.225 kg/m3), A as the vehicle cross-sectional area (5 m2), and Fp as the thrust parameter (30 N/%pedal).

Control System Design
The first step in controller design is to list the PV (process variable), OP (controller output), SP (controller set point), and any potential DVs (disturbance variables). The three elements that create feedback control are a sensor, actuator, and controller.

**Element**	

OP: Actuator	Gas Pedal Position

CV: Controller SetPoint	

PV: Measurement (Sensor)	

DV: Disturbance variables	

**Cruise Control**

Desired Speed (mph or km/hr)

Speedometer, measured velocity

Hills, wind, cargo + passenger load

Fit to First-Order Model

A first step in determining acceptable PID tuning parameters is to approximate the system response with a first-order plus dead-time (FOPDT) model. This can either be done approximately with graphical methods and a step response or more precisely with optimization. In this case, use the step response obtained from the simulation above to obtain parameters

![](https://private.codecogs.com/gif.latex?K_p%2C%20%5Ctau_p%2C%20and%20%5Ctheta_p.)

![](http://apmonitor.com/pdc/uploads/Main/auto_simulation.png)
