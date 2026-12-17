---
name: Adjustable Stiffness Ankle Prosthesis
tools: [OnShape, Fabrication]
image: /assets/ankle/spring_meas.gif
permalink: /projects/ankle
description: Developed adjustable stiffness mechanism to be used in an ankle prosthesis
---

{% include elements/youtube.html id="yXcibW0gLho" %}

## Overview
The core of this project is an adjustable stiffness rotary joint, essentially a tunable torsion spring. There are a wide range of applications for such a device, such as in compliant robots, but this specific design was created to be used as an ankle prosthesis. As a person walks, the effective rotary spring stiffness of their ankle increases with step frequency, but many commercially available foot prostheses aren't adjustable during use, confining their user to a narrow band of walking speeds. This projects aims to allow a prosthesis user to comfortably walk at a wider range of speeds.


<details>
    <summary class="text-monospace"><b>Click here to read a summary of previous work...</b></summary>
    {% include elements/figure.html image="assets/ankle/versions.png" caption="Metzger and Clawson's linear spring prototypes and the magnetic prototype"%}

    Previous versions of this project used linear compression spring mechanisms: as the number of engaged coils increases, spring stiffness decreases (Refs. {% include elements/ext_link.html link="https://lizmetzger.github.io/portfolio/2023/12/07/Dynamic-Impedance-Prosthetic-Ankle-From-Scratch/" text="1"%}, 2). These mechanisms were successful in modifying the stiffness of the spring and overall ankle mechanism, but the size of the springs needed to achieve the target stiffnesses were a barrier to miniaturization of the device. The use of compression springs also requires that the device uses two spring mechanisms: one each for dorsiflexion and plantarflexion.
</details>


## Adjustable Stiffness Rotary Spring
Two  mechanisms were proposed to adjust the stiffness of this device. The first was a radial cantilever with moving supports inspired by a spring in the knee of the Open Source Leg from the Neurobionics Lab at the University of Michigan ({% include elements/ext_link.html link="https://neurobionics.robotics.umich.edu/research/wearable-robotics/open-source-leg/" text="Ref. 3"%}). This concept was rejected due to the high number of moving parts required for moving the supports and the difficulty of miniturization. The second concept was generally magents. Force between magenets decreases with the square of distance, meaning that high forces can be achieved within a small footprint and that only small movements are necssary to tune the forces.

 <div class="row">
   <div class="two_column">
    {%include elements/figure.html image="assets/ankle/cant.gif" caption="Proof of concept for rejected variable-support catilever mechanism. Stiffness of central shaft increases as black supports move towards center."%}
  </div>
  <div class="two_column">
    {% include elements/figure.html image="assets/ankle/mag1.gif" caption="Proof of concept for initial magnetic mechanism. Stiffness of inner disk increases as outer disks are aligned."%}
  </div>
</div>

After experimentation and research, a design from Dawei Che was chosen as the base for this project ({% include elements/ext_link.html link="https://doi.org/10.1109/ECCE47101.2021.9595267" text="Ref. 4"%}). Many of its properties are well suited to our requirements: the spring is rotary instead of linear, the return response is linear (the spring stiffness k, measured in N*m/rad, is constant across a range of displacement angles), and the amount of axial movement required for adjusting the stiffness of the device is small.


### Magnet Spring Design
The main components of the magnetic mechanism are the inner rotor with magnets arranged with fields tangent to the rotor and an outer stator with magnets arranged radially. The axial thickness of the magnets are all equal, but the rotor has multiple layers of magnets, with one set of magnets anti-parallel to the others. When the stator is placed around a set of magnets all polarized in the same directions, the return torque of the mechanism is at its highest. As the stator is translated axially across the rotor, anti-parallel rotor magnets enter the stator and add an opposing torque, reducing the return response.

 <div class="row">
   <div class="two_column">
    {% include elements/figure.html image="assets/ankle/spring_meas.gif" caption="Tracking crank angle (degrees) when adding weights"%}
  </div>
  <div class="two_column">
    {% include elements/figure.html image="assets/ankle/adjust.gif" caption="Moving the stator ring from zero stiffness to max stiffness"%}
  </div>
</div>

To adjust the stator position, the stator is mounted on linear shafts and is translated with rack and pinion on one side. When the mechanism's rotor is rotated within the stator, the restoring force has both a rotational and axial component. To resist the axial force on the stator, the adjustment mechanism is driven by a high ratio worm gear transmission, which effectively locks in place when unpowered.

This design uses 1/4" x 1/4" x 3/4" N52 bar magnets embedded in paramagnetic 3D prints for both the stator and rotor. The rotor contains three rings of 16 magnets each. The rotor contains two rings of 24 magnets each. Most of the device's body is made of aluminum, but steel shafts were used for both the rotary components and the linear stator adjustment. While the magnetic properties of the shafts don't appear to affect the performance of the spring mechanism, the combination of magnetized shafts and 96 N52 magnets made assembly of the device take a little longer than it would without them.

## Prosthetic Constraints
Use of this device as prosthesis, specifically as an ankle, adds a few spcific constraints. In order for this ankle to connect to a traditional prosthetic foot, there is space on the output plate for a square based prosthetic pyramid adapter, but the adapter component has not been added. It's often a goal to minimize the volume and weight of any device, but this is doubly true in this application. A heavy ankle at the end of a user's leg is far more fatiguing to use than a lower limb prosthesis already is. In addition to minimizing the weight and volume, minimizing the height is of particular focus, so that the ankle prosthesis can be used by people with varying residual limb lengths. To minimize the height of the device, two stages of gears are used between the output and spring shafts, as the required height for a 4:1 speed reduction is greater than two 2:1 reductions.

Customizing the stiffness of a prosthetic foot's effective ankle is sometimes done by changing out elastomer bumpers placed between the leg side and foot side of the prosthesis. This device was designed with flat plates between the case of the magnetic mechanism (leg side) and the output plate (foot side) to allow this type of adjustment. The bumpers also add a baseline stiffness to the device; with the target stiffness of 300 ± 50 N\*m/rad, the magnetic mechanism only has to provide a range of 0-100 N\*m/rad, while the bumper provides 250 N*m/rad of stiffness to the device.

{%include elements/figure.html image="assets/ankle/constraints.png" caption="Early model the device showing two-stage gearing (green outline) and one of the elastomer bumpers (red outline)"%}


## References
[1] L. Metzger. "Dynamic Impedance Prosthetic Ankle From Scratch." Liz Metzger's Portfolio. Accessed: 1 Dec. 2026. [Online]. Available: {% include elements/ext_link.html link="https://lizmetzger.github.io/portfolio/2023/12/07/Dynamic-Impedance-Prosthetic-Ankle-From-Scratch/" text="https://lizmetzger.github.io/portfolio/2023/12/07/Dynamic-Impedance-Prosthetic-Ankle-From-Scratch"%}

[2] D. Clawson "Design of an Adjustable Stiffness Ankle Prosthesis," M.S. thesis, Dept. Biomed. Eng., Northwestern Univ., IL, USA, 2026

[3] "Open Source Leg" Neurobionics Lab. Accessed: 1 Dec. 2026. [Online.] Available: {% include elements/ext_link.html link="https://neurobionics.robotics.umich.edu/research/wearable-robotics/open-source-leg/" text="https://neurobionics.robotics.umich.edu/research/wearable-robotics/open-source-leg/"%}

[4] D. Che, "An Adjustable Stiffness Torsional Magnetic Spring with a Linear Stroke Length," *2021 IEEE Energy Conversion Congress and Exposition*, October 2021, {% include elements/ext_link.html link="https://doi.org/10.1109/ECCE47101.2021.9595267" text="doi:10.1109/ECCE47101.2021.9595267"%}