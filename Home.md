
A self-driving car company has requested a speed controller for their new model of electric autonomous vehicles. Unlike standard cruise control systems, this speed controller must manage transitions between all velocities ranging from 0 to 25 m/s (56 mph or 90 km/hr).

![](https://private.codecogs.com/gif.latex?%5Cfrac%7Bd%28m%5C%2Cv%29%7D%7Bdt%7D%20%3D%20%5Csum%20F)

The speed controller changes a gas pedal (%) input that adjusts the electrical current to the motor, creates a torque on the drive train, applies forward thrust from wheel contact on the road, and changes the velocity of the vehicle. Regenerative braking is part of this application by allowing the gas pedal to go from -50% to 100%. Decreases in velocity are also due to resistive forces. Negative velocities (backward driving) is highly undesirable.

![](https://private.codecogs.com/gif.latex?m%5Cfrac%7Bdv%28t%29%7D%7Bdt%7D%20%3D%20F_p%20u%28t%29%20-%20%5Cfrac%7B1%7D%7B2%7D%20%5Crho%20%5C%2C%20A%20%5C%2C%20C_d%20v%28t%29%5E2)
