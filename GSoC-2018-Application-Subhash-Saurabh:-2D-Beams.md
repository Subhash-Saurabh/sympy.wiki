# Continuum Mechanics 2D Beam solving system 
## About Me
### Basic Information
**Name** : Subhash Saurabh

**University**: Indian Institute of Technology, Guwahati

**Major**: Civil Engineering

**Email**: subhashsaurabh419@gmail.com

**Github**: Subhash-Saurabh

**Timezone**: IST (UTC +5:30)

### Personal Background
My name is Subhash Saurabh a third year undergraduate at IIT Guwahati,India.  I was very much interested in learning Mathematics since my high schools. After joining the university, I got exposed towards the field of Computer Science and I was very much interested in it. Even though my major is in Civil Engineering I have therefore taken many courses related to Computer Science and Mathematics such as Probability and Statistics , Real and Complex Analysis, Data Structures and Algorithms and Machine Learning.

## Programming Details
### Platform
I am currently using Ubuntu 14.04 LTS and Atom as my primary text editor.

## Project
### Introduction
In GSOC 2016 Continuum mechanics package was added to sympy. In this project I plan to improve this package.
I have also taken courses such as Solid Mechanics, Structural Engineering (I & II) that will help me in implementing the project. 
### Plan and Prototype
#### 1. Plotting of shear force, bending moment, slope and deflection
Methods like `plot_shear_force()`, `plot_bending_moment()`, `plot_deflection()`, `plot_slope()` will be implemented which returns plots of shear force, bending moment, deflection and slope respectively.

**Implementation**

For `plot_shear_force()`
1. First compute shear_force using the method `shear_force()` .
2. Using offset value of Singularity Function compute equation of shear_force in piecewise form.
3. Using plot class of plotting module plot the shear_force.

Other plotting method will also be implemented in the same way.

#### 2. Influence Line Diagram(ILD)
