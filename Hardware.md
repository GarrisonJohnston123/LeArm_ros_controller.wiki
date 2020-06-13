This page details all the hardware needed to control the robot in ROS using this package. Other hardware configurations may be possible, but this is the setup used to develop the package.

## Bill of Materials

| Description | Picture | Vendor | Part Number/Name and Link | Cost | Quantity | 
| --- | --- | --- | --- | --- | --- |
| The main robot arm, gripper, actuators, and power supply used for the project | ![LeArm](https://cdn.shopify.com/s/files/1/0084/2799/5187/products/LeArm_2_2048x2048.jpg?v=1564655407) | HiWonder | [LeArm](https://www.hiwonder.hk/products/learm-hiwonder-smart-6dof-robotic-arm) | $189.99 | 1 |
| 16-Channel 12-bit PWM/Servo Shield | ![PWM Shield](https://cdn-shop.adafruit.com/970x728/1411-02.jpg) | Adafruit | [1411](https://www.adafruit.com/product/1411) | $17.50 | 1 |
| Arduino compatible microcontroller | ![Arduino](https://cdn-shop.adafruit.com/970x728/2488-09.jpg) | Adafruit | [2488](https://www.adafruit.com/product/2488) | $17.50 | 1 |
| Power supply to servo shield adapter | ![adapter](https://cdn-shop.adafruit.com/970x728/368-03.jpg) | Adafruit | [368](https://www.adafruit.com/product/368) | $2.00 | 1 |

## Setup Instructions
### Assembling the LeArm
The LeArm manufacturer has a great video detailing how to assemble the robot. The video can be found by clicking on the image below. 

[![](http://img.youtube.com/vi/8U6sWG6N5w8/0.jpg)](http://www.youtube.com/watch?v=8U6sWG6N5w8 "LeArm assembly")

The end of the video shows how to assemble the provided controller. However, this package uses the Adafruit METRO 328 controller paired with an adafruit servo shield (see the [Bill of Materials](#bill-of-materials) section). The steps to set up this controller can be found in the coming sections.

### Assembling the Servo Shield 
Adafruit has a great set of assembly instructions for the servo shield used in this package. The instructions can be found here: https://learn.adafruit.com/adafruit-16-channel-pwm-slash-servo-shield/assembly

### Wiring
First, mount the servo shield to the controller and then attach the power supply adapter by cutting two small pieces of wire and inserting them into the screw terminals on both the power supply adapter and the servo shield. Next, insert the servo connectors into the servo shield. There are sixteen servo slots on the shield numbered 0 through 15. Make sure to wire the servo closest to the base (the yaw joint) to slot 0 and then, counting from the base to the gripper, wire each servo sequentially until the gripper is inserted into slot 5. Lastly, insert the power supply provided in the LeArm kit into the power supply adapter and connect the microcontroller to your computer using a micro-usb cable.

## Photos
<img src="https://github.com/GarrisonJohnston123/LeArm_ros_controller/wiki/Images/controller.jpg" alt="Controller" width="80%">
<img src="https://github.com/GarrisonJohnston123/LeArm_ros_controller/wiki/Images/robot.jpg" alt="Controller" width="80%">
     
 