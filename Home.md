Welcome to the Geant4-RotatedSM wiki!

For this project and the Geant4-DropSM repository, I was using Geant4 (a toolkit, based in C++, for simulating particles passing through matter). Geant4 is typically used by particle and nuclear physicists but can also be used for medical and space sciences. This project was used specifically to effective calculate the solid angle differences between a point-source radioactive sample and a radioactive sample diluted in HCl acid contained in a vial. A calculation of the point source geometry is fairly straight forward, can be done by hand without the use of simulations, and can be found in textbooks. However, a cylinder-based geometry is not as straightforward. Therefore to calculate the differences, I recreated the following pieces in the simulation:
- A point-source object
- A vial based object (including the conical base)
- The sample holders (thin plastic for the point-source and the thick plastic vial and lid for the vial based object).
- Detector housing including the thin Beryllium window and the aluminum casing.
- The lead bricks surrounding the detectors to reduce naturally produced background radiation.

I placed a Scoring Meshing (hence "SM" in the title) at the location for the front of the germanium crystal inside the detector housing. I then simulated 100s of thousands of decays at the specified energy and randomized within the sample geometry. The Scoring Mesh recorded the number of decays to reach it and comparing to the number of total decays, I was able to get a comparative solid angle between the point-source and the vial based object.  In this particular case, simulations of the detector's function were unnecessary as I wanted a comparison between the solid angles.

The following picture is from the simulations. In blue is the detector housing (aluminum), in white is the plastic sample holder and vial, in red is the radioactive solution, and in green are the simulated gamma-ray decays. The picture is at an angle. In truth, the detectors in blue are face to face with the vial directly in between them. 

![Vial Simulation](https://github.com/kostdiek/Geant4-RotatedSM/blob/master/Vial_beam25_tilt.png)

And zoomed in:

![Zoomed in Vial Simulation](https://github.com/kostdiek/Geant4-RotatedSM/blob/master/Vial_zoom_beam25_tilt.png)

Another picture with the sample color labels, at a different angle (straight on):

![Straight on view](https://github.com/kostdiek/Geant4-RotatedSM/blob/master/Vial_zoom.png)
