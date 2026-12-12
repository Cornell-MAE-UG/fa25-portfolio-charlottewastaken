---
layout: project
title: System Dynamics
description: Supersonic aircraft control systems and linearized state-space models of pitch and propulsion.
technologies: [State-space modeling, Flight dynamics, Control systems]
---

**EsNaVaCha Air — Cornell University**  
**MAE 3260 Final Groupwork · December 7, 2026**

[Read the original report (PDF)]({{ '/assets/system-dynamics-report.pdf' | relative_url }})

### Table of Contents

1. [Abstract](#abstract)
2. [Background](#background)
3. [Existing Control Systems](#existing-control-systems)
4. [Linearized State Space Model of Jet with Pitch](#linearized-state-space-model-of-jet-with-pitch)
5. [Propulsion System Linearized State Space Model](#propulsion-system-linearized-state-space-model)
6. [References](#references)

## Abstract

Our group landed on this topic after discussing our interests, involvements, and majors. Our group includes a student in Air Force ROTC and Design Build Fly Project Team, a physics major, and two students interested in concentrating in aerospace, so this project is a good combination of our interests.

We are interested in exploring the system dynamics of supersonic jets, and specifically how the intense aerodynamic forces caused by supersonic turbulence impact jet dynamics and control system operation. Some particular areas of research will be the following: (1) background research into how supersonic flight speeds influence flight control in comparison to subsonic flight, (2) exploration of existing control systems for supersonic planes via case studies (3) modeling supersonic propulsion as a state-space model and (4) developing a state-space model to represent vehicle dynamics due to supersonic turbulence.

## Background

Flight controls can be split into two systems, primary and secondary flight systems. Primary control refers to the surfaces that the pilot can control, ailerons, elevator, rudder. These parts control roll, pitch, and yaw. Secondary flight controls use Flaps and Trim to improve the flight performance. These features control the lift and drag forces that the plane experiences. Subsonic flights also use automated control systems that use both open-loop and closed-loops, such as Autopilot, Autothrottle and Automatic trim. Autopilot uses sensors to record data like speed, direction, and altitude to feed to the control system and stabilize the altitude of the plane. Autothrottle similarly uses feedback on the mach number to hold the target airspeed. These systems work alone well for subsonic flight because it experiences smooth airflow. This means that pressure gradients are gradual, as caused by the pressure disturbances traveling at the speed of sound while the plane trains behind.

Conditions for supersonic flight change because of shock waves, it’s now traveling through compressible flow. Pressure waves travel at the speed of sound and during supersonic flight the plane travels ahead of them. This causes an instantaneous jump in pressure, temperature, and density created by the Mach cone that forms. Under these conditions, the closed loop systems used to control subsonic flight become inefficient. Panels attached to the wings or tail of the plane cannot affect the air in front of it, and therefore can barely change lift. Additionally, the aerodynamic center shifts, making the aircraft resist pitch and be stable. This is why supersonic planes use additional closed loop systems and have different geometries to control more parts of the aircraft.

For example, most supersonic aircraft use integrated inlet control and have an all-moving tailplane. The air that enters the engine through the inlet is slowed down to subsonic speed before it enters the engine compressor. The inlet does this using shock waves which form when the supersonic air meets the inlet’s geometry. In this case the sensors trigger movable inlet parts to adjust the position of these shocks as flight speed changes.

All these functions rely on several systems. The following section will explore existing systems that help with this.

## Existing Control Systems

The fly-by-wire is the term used to describe flight-control systems that use computers in order to process the control inputs that are made from the pilot or autopilot. These are able to send signals to the flight control surface actuators. The inputs are read by the computer which are then able to determine how to move the control surface to best achieve what the pilot wants. The advantages of the fly-by-wire are reduced weight, improved reliability, damage tolerance, and more effective control which are all essential for a highly maneuverable aircraft like a supersonic jet. Using the fly-by-wire is able to ensure that if there is any increase in angle of attack or sideslip that are unintended are quickly and automatically taken care of.

Aircraft can also use Relaxed Static Stability (RSS). This is used in supersonic jets in order to reduce or completely eliminate natural aerodynamics stability. One of the reasons that aircrafts use RSS is to be able to lower trim drag by having smaller tail surfaces and reduced downward tail loads cuts total drag during high speed and supersonic cruise. Additionally, RSS allows for there to be less natural resistance to pitch changes which enables supersonic jets to maneuver more responsively at subsonic and transonic speeds. This is due to the center of gravity of the aircraft being moved to or behind the center of lift. There is then no longer a natural force that pulls back the nose of the aircraft to level flight, so the aircraft is then able to have resistance to pitch up or down.

<figure style="max-width: 650px; margin: 1.5rem auto; text-align: center;">
  <a href="{{ '/assets/images/system-dynamics/figure-1.png' | relative_url }}">
    <img src="{{ '/assets/images/system-dynamics/figure-1.png' | relative_url }}" alt="Boeing 777 fly-by-wire control system diagram showing computers, actuators, and supporting systems." loading="lazy" style="width: 100%; height: auto; border-radius: 8px;">
  </a>
  <figcaption style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Figure 1.</figcaption>
</figure>

RSS requires control surfaces to respond quickly to computer commands. Traditional hydraulic systems provide strong, fast control but add weight and can be affected by leaks. Electro-hydrostatic actuators use separate electric motors and pumps at each control surface, reducing the need for hydraulic lines but sometimes providing less force and slower responses. Propulsion also requires careful control because supersonic inlets use shock waves to slow incoming air. Controllers adjust the inlet and engine settings to keep these shock waves stable and prevent sudden airflow and thrust loss.

Together, these systems show that supersonic flight control is a coordinated problem across flight surfaces, actuators, and propulsion. Supersonic flight shifts the aerodynamic center aft, and RSS trades natural stability for lower drag and greater maneuverability. That trade is only possible because fly-by-wire computers and fast actuators continuously stabilize an aircraft that could not be flown by a pilot alone. This also sets up the modeling work in our project. The relationship between aircraft stability, feedback, and actuator speed can be captured with transfer functions, pole locations, and frequency response, and the open-loop versus closed-loop comparison of propulsion control builds on the same ideas. Understanding how these existing systems are built gives us the foundation to represent and analyze them in the rest of this project.

## Linearized State Space Model of Jet with Pitch

A jet that flies with supersonic speed, or Mach > 1, undergoes turbulence different from subsonic jets and therefore has a different dynamic response. In this project, we choose a simplified model of a jet as a rigid body which can move only in the x- and z-direction and can rotate only about the y-axis (i.e., pitch), as seen in Figure 2.

<figure style="max-width: 650px; margin: 1.5rem auto; text-align: center;">
  <a href="{{ '/assets/images/system-dynamics/figure-2.png' | relative_url }}">
    <img src="{{ '/assets/images/system-dynamics/figure-2.png' | relative_url }}" alt="Jet rigid-body diagram with its coordinate axes labeled." loading="lazy" style="width: 100%; height: auto; border-radius: 8px;">
  </a>
  <figcaption style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Figure 2: Axes labeled on jet rigid body.</figcaption>
</figure>

To start, assume we are modeling a 6 degree-of-freedom jet that can rotate about and move along any of the three Cartesian axes. We define **V** = (u, v, w) as the linear velocity vector and **Ω** = (p, q, r) as the rotational velocity vector corresponding to the **r** = (x, y, z) position vector. Given the translational velocity due to rotation **Ω** × **r**,

<figure style="max-width: 600px; margin: 1.5rem auto; text-align: center;">
  <a href="{{ '/assets/images/system-dynamics/equations-01-03.png' | relative_url }}">
    <img src="{{ '/assets/images/system-dynamics/equations-01-03.png' | relative_url }}" alt="Equations 1–3: x dot = u + qz − ry; y dot = v + rx − pz; z dot = w + py − qx." loading="lazy" style="width: 100%; height: auto; border-radius: 8px;">
  </a>
  <figcaption style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Equations (1)–(3).</figcaption>
</figure>

Returning to the simplification that the jet can only move along the x-axis and z-axis and rotate about the y-axis, we can set v = r = p = 0. Now, taking the derivative of each of these equations with respect to time, plugging in ẋ from (1) and ż from (3), and eliminating v, r, and p,

<figure style="max-width: 600px; margin: 1.5rem auto; text-align: center;">
  <a href="{{ '/assets/images/system-dynamics/equation-04.png' | relative_url }}">
    <img src="{{ '/assets/images/system-dynamics/equation-04.png' | relative_url }}" alt="Equation 4: mass times acceleration equals m(u dot + qw) in the x direction plus m(w dot − qu) in the z direction." loading="lazy" style="width: 100%; height: auto; border-radius: 8px;">
  </a>
  <figcaption style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Equation (4).</figcaption>
</figure>

Implementing Euler’s angles to determine the orientation of the body axes of a flight vehicle with respect to the gravity vector, we consider small perturbations of the axes due to the angles ψ (yaw), θ (pitch), and ϕ (roll). Here, we assume ψ = ϕ = 0, leaving the transformation matrix,

<figure style="max-width: 600px; margin: 1.5rem auto; text-align: center;">
  <a href="{{ '/assets/images/system-dynamics/equation-05.png' | relative_url }}">
    <img src="{{ '/assets/images/system-dynamics/equation-05.png' | relative_url }}" alt="Equation 5: pitch rotation matrix with rows [cos theta, 0, −sin theta], [0, 1, 0], and [sin theta, 0, cos theta]." loading="lazy" style="width: 100%; height: auto; border-radius: 8px;">
  </a>
  <figcaption style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Equation (5).</figcaption>
</figure>

We can use the transformation matrix to find the x-, y-, and z-component of gravity as the jet undergoes pitch. Assuming at level flight the gravity vector initially points along the z-axis,

<figure style="max-width: 600px; margin: 1.5rem auto; text-align: center;">
  <a href="{{ '/assets/images/system-dynamics/equation-06.png' | relative_url }}">
    <img src="{{ '/assets/images/system-dynamics/equation-06.png' | relative_url }}" alt="Equation 6: the pitch rotation transforms gravity into [−g0 sin theta, 0, g0 cos theta]." loading="lazy" style="width: 100%; height: auto; border-radius: 8px;">
  </a>
  <figcaption style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Equation (6).</figcaption>
</figure>

Using Newton’s Second Law, we can write the full force equation as

<figure style="max-width: 600px; margin: 1.5rem auto; text-align: center;">
  <a href="{{ '/assets/images/system-dynamics/equation-07.png' | relative_url }}">
    <img src="{{ '/assets/images/system-dynamics/equation-07.png' | relative_url }}" alt="Equation 7: aerodynamic forces plus the rotated gravity force equal the mass times body-axis acceleration." loading="lazy" style="width: 100%; height: auto; border-radius: 8px;">
  </a>
  <figcaption style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Equation (7).</figcaption>
</figure>

where X, Y, and Z are the external aerodynamic forces acting on the jet along each respective axis.

A state space model requires a linear differential equation, but this one is not linear in theta. To linearize it, we can use the small angle approximation. In the context of the jet, we assume that the jet mostly flies level, and it’s pitch consists only of small perturbations in the angle θ. Then the pitch angle θ = Δθ, and sin(Δθ) ≈ Δθ and cos(Δθ) ≈ 1.

Additionally, because we are using the small angle approximation, we must assume that the variables q (pitch velocity) becomes Δq, w (linear z-velocity) becomes Δw, and u (linear x-velocity) becomes u₀ + Δu where u₀ is the jet’s initial velocity in the x-direction. Similarly, X → ΔX and Z → Z₀ + ΔZ, where the initial external forces in the Z-direction Z₀ is just −mg.

Ultimately, we end up with the velocity equations,

<figure style="max-width: 600px; margin: 1.5rem auto; text-align: center;">
  <a href="{{ '/assets/images/system-dynamics/equations-08-11.png' | relative_url }}">
    <img src="{{ '/assets/images/system-dynamics/equations-08-11.png' | relative_url }}" alt="Equations 8–11 from the report: linearized longitudinal velocity, vertical velocity, pitch-rate, and pitch-attitude equations." loading="lazy" style="width: 100%; height: auto; border-radius: 8px;">
  </a>
  <figcaption style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Equations (8)–(11).</figcaption>
</figure>

where ΔM is the small perturbation in pitching moment (i.e., the change in aerodynamic forces that cause rotation about the y-axis), and I<sub>y</sub> is the moment of inertia about the y-axis. We implement supersonic speed by setting u₀, the initial x-velocity, equal to the Mach number M₀ times the airspeed a at the a specified altitude.

From these equation, we can craft our state space model using state variables and inputs

<figure style="max-width: 600px; margin: 1.5rem auto; text-align: center;">
  <a href="{{ '/assets/images/system-dynamics/equation-12.png' | relative_url }}">
    <img src="{{ '/assets/images/system-dynamics/equation-12.png' | relative_url }}" alt="Equation 12: state vector [delta u, delta w, delta q, delta theta] and input vector [delta X, delta Z, delta M]." loading="lazy" style="width: 100%; height: auto; border-radius: 8px;">
  </a>
  <figcaption style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Equation (12).</figcaption>
</figure>

Then our state small model is the following:

<figure style="max-width: 600px; margin: 1.5rem auto; text-align: center;">
  <a href="{{ '/assets/images/system-dynamics/equation-13.png' | relative_url }}">
    <img src="{{ '/assets/images/system-dynamics/equation-13.png' | relative_url }}" alt="Equation 13: the report&#x27;s four-state pitch model, x dot = Ax + Bu, with the A and B matrices shown in full." loading="lazy" style="width: 100%; height: auto; border-radius: 8px;">
  </a>
  <figcaption style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Equation (13).</figcaption>
</figure>
<figure style="max-width: 600px; margin: 1.5rem auto; text-align: center;">
  <a href="{{ '/assets/images/system-dynamics/equation-14.png' | relative_url }}">
    <img src="{{ '/assets/images/system-dynamics/equation-14.png' | relative_url }}" alt="Equation 14: the report&#x27;s output matrix scales longitudinal velocity by 1/a and vertical velocity by 1/(M0 a), and retains the two pitch states; the feedthrough matrix is zero." loading="lazy" style="width: 100%; height: auto; border-radius: 8px;">
  </a>
  <figcaption style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Equation (14).</figcaption>
</figure>

The system’s outputs include the change in Mach number Δu/a, angle of attack ≈ Δw/(M₀a), pitch angle Δq, and pitch attitude Δθ, as these are common variables that flight controllers want to track. Using this state space model, we could derive the system’s eigenvalues and eigenvectors, which are the natural frequencies and mode shapes of the jet.

## Propulsion System Linearized State Space Model

In addition to pitch control, propulsion control is another control problem critical to supersonic flight. A simplified state-spaced model can be used to make a preliminary assessment of system behavior for different flight conditions and control systems.

The goal of the control problem is to maintain a desired cruise velocity at varying atmospheric static conditions (pressure, temperature, and Mach number), while accounting for atmospheric disturbances. Several challenges exist in this control problem. The flight envelope is large with widely varying operating conditions. Additionally, the flight dynamics of the aircraft are largely non-linear and involve many states.

As such, assumptions and simplifications are made to model the system:

1. 2D model—the plane is modeled in the xz-plane only.
2. The flight dynamics—particularly drag and thrust—are linearized around an assumed operating range. Particularly, the operating point of Mach number between 1.5 and 2.0 is focused on.

From these assumptions, the state space model follows. The state variables are velocity (V) and thrust (T), the input variable is the throttle command, and the output is velocity (V) and thrust (T). The ODE’s that govern the system are derived from a force balance on the aircraft in the horizontal direction, consisting of drag and thrust.

<figure style="max-width: 600px; margin: 1.5rem auto; text-align: center;">
  <a href="{{ '/assets/images/system-dynamics/equations-15-17.png' | relative_url }}">
    <img src="{{ '/assets/images/system-dynamics/equations-15-17.png' | relative_url }}" alt="Equations 15–17: m V dot = T − D; V dot = (T − D)/m; V dot = T/m − rho S CD V squared/(2m)." loading="lazy" style="width: 100%; height: auto; border-radius: 8px;">
  </a>
  <figcaption style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Equations (15)–(17).</figcaption>
</figure>

The steady-state thrust is defined as proportional to the throttle command, where K<sub>T</sub> is the throttle-to-thrust gain.

<figure style="max-width: 600px; margin: 1.5rem auto; text-align: center;">
  <a href="{{ '/assets/images/system-dynamics/equation-18.png' | relative_url }}">
    <img src="{{ '/assets/images/system-dynamics/equation-18.png' | relative_url }}" alt="Equation 18: commanded thrust equals KT times the throttle command delta T." loading="lazy" style="width: 100%; height: auto; border-radius: 8px;">
  </a>
  <figcaption style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Equation (18).</figcaption>
</figure>

However, engines cannot produce thrust instantaneously due to physical effects; there is a time constant that defines the time to reach steady state after the initial input command. During this system response, we assume that the rate of change of thrust is proportional to the error between the commanded (input) thrust and current thrust.

<figure style="max-width: 600px; margin: 1.5rem auto; text-align: center;">
  <a href="{{ '/assets/images/system-dynamics/equation-19.png' | relative_url }}">
    <img src="{{ '/assets/images/system-dynamics/equation-19.png' | relative_url }}" alt="Equation 19: dT/dt is proportional to commanded thrust minus current thrust." loading="lazy" style="width: 100%; height: auto; border-radius: 8px;">
  </a>
  <figcaption style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Equation (19).</figcaption>
</figure>

We introduce a time constant, and write a final ODE for thrust as a function of the input:

<figure style="max-width: 600px; margin: 1.5rem auto; text-align: center;">
  <a href="{{ '/assets/images/system-dynamics/equations-20-21.png' | relative_url }}">
    <img src="{{ '/assets/images/system-dynamics/equations-20-21.png' | relative_url }}" alt="Equations 20–21: first-order thrust response with time constant tau, ending in T dot = (KT delta T − T)/tau." loading="lazy" style="width: 100%; height: auto; border-radius: 8px;">
  </a>
  <figcaption style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Equations (20)–(21).</figcaption>
</figure>

From the system’s ODEs, the goal is to define the state space and output equations, in the forms ẋ = Ax + Bu and y = Cx + Du. To express the system linearly like this though, the ODEs need to be linearized about the expected operating condition — particularly the drag ODE, which contains a nonlinear velocity term.

To linearize the velocity ODE, V and T are expressed as perturbations from set steady state values. From this, for the squared velocity term in the expression, we can write an approximate linear expression for velocity at small perturbations:

<figure style="max-width: 600px; margin: 1.5rem auto; text-align: center;">
  <a href="{{ '/assets/images/system-dynamics/equations-22-25.png' | relative_url }}">
    <img src="{{ '/assets/images/system-dynamics/equations-22-25.png' | relative_url }}" alt="Equations 22–25: V = V0 + delta V, T = T0 + delta T, and V squared is approximated by V0 squared + 2 V0 delta V." loading="lazy" style="width: 100%; height: auto; border-radius: 8px;">
  </a>
  <figcaption style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Equations (22)–(25).</figcaption>
</figure>

Additionally, to account for supersonic effects in drag that create variation in the drag coefficient with the Mach number, a linear approximation of the drag coefficient is made around the operating condition:

<figure style="max-width: 600px; margin: 1.5rem auto; text-align: center;">
  <a href="{{ '/assets/images/system-dynamics/equation-26.png' | relative_url }}">
    <img src="{{ '/assets/images/system-dynamics/equation-26.png' | relative_url }}" alt="Equation 26: CD(M) is approximately CD,0 + km(M − M0)." loading="lazy" style="width: 100%; height: auto; border-radius: 8px;">
  </a>
  <figcaption style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Equation (26).</figcaption>
</figure>

Altogether, the final linearized ODEs for thrust and drag come out to:

<figure style="max-width: 600px; margin: 1.5rem auto; text-align: center;">
  <a href="{{ '/assets/images/system-dynamics/equations-27-28.png' | relative_url }}">
    <img src="{{ '/assets/images/system-dynamics/equations-27-28.png' | relative_url }}" alt="Equations 27–28: the report&#x27;s linearized velocity and thrust differential equations about the operating point." loading="lazy" style="width: 100%; height: auto; border-radius: 8px;">
  </a>
  <figcaption style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Equations (27)–(28).</figcaption>
</figure>

From these ODEs, the following state space model can be derived:

<figure style="max-width: 600px; margin: 1.5rem auto; text-align: center;">
  <a href="{{ '/assets/images/system-dynamics/equations-29-31.png' | relative_url }}">
    <img src="{{ '/assets/images/system-dynamics/equations-29-31.png' | relative_url }}" alt="Equations 29–31: the two-state propulsion model for delta V and delta T, including its full A matrix and B = [0, KT/tau] transposed." loading="lazy" style="width: 100%; height: auto; border-radius: 8px;">
  </a>
  <figcaption style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Equations (29)–(31).</figcaption>
</figure>

From this state space, like for the jet pitch state space, we could derive the system’s eigenvalues and eigenvectors, giving the natural frequencies and mode shapes. A closed loop proportional control system is recommended to monitor this system to ensure that it is not only stable, but is able to settle at the desired cruise velocity.

As discussed, real-life aircraft control systems integrate propulsion and pitch control, and propulsion and pitch dynamics are intricately linked in flight. Moreover, two independently stable control systems in this case do not necessarily mean the integrated system is stable. Future analysis should explore the transfer functions and control relationship between the pitch and propulsion system state spaces.

## References

[1] Dollyhigh, S. M. *Subsonic and Supersonic Longitudinal Stability and Control Characteristics of an Aft-Tail Fighter Configuration with Cambered and Uncambered Wings and Cambered Fuselage.*

[2] [Fly-By-Wire — SKYbrary Aviation Safety](https://skybrary.aero/articles/fly-wire). Accessed 7 Dec. 2026.

[3] Leishman, J. Gordon. [*Supersonic Flight Vehicles*](https://eaglepubs.erau.edu/introductiontoaerospaceflightvehicles/chapter/supersonic-flight-vehicles/). Jan. 2023. eaglepubs.erau.edu.

[4] Maikap, Spandan, et al. “Active Flow Control of Supersonic Jet Using Streamwise Pulsed Blowing.” *AIAA Journal*, vol. 60, no. 9, 2022, pp. 5150–64. American Institute of Aeronautics and Astronautics. [doi:10.2514/1.J061420](https://doi.org/10.2514/1.J061420).

[5] Orme, John, and Timothy Conners. “Supersonic Flight Test Results of a Performance Seeking Control Algorithm on a NASA-15 Spacecraft.” *30th Joint Propulsion Conference and Exhibit*, American Institute of Aeronautics and Astronautics. American Institute of Aeronautics and Astronautics. [doi:10.2514/6.1994-3210](https://doi.org/10.2514/6.1994-3210). Accessed 7 Dec. 2026.

[6] Stengel, Robert. *12. Control Devices and Systems - 2018.*

[7] Steven. “Breaking the Sound Barrier: How Supersonic Flight Changes Aircraft Stability.” *iLearn Engineering®*, 13 Mar. 2026. [Article](https://www.ilearnengineering.com/aerospace/breaking-the-sound-barrier-how-supersonic-flight-changes-aircraft-stability).

[8] Wang, Lixin, et al. “Flight Characteristics of Supersonic Civil Aircraft.” *Chinese Journal of Aeronautics*, Nov. 2026, p. 104594. ScienceDirect. [doi:10.1016/j.cja.2026.104594](https://doi.org/10.1016/j.cja.2026.104594).

[9] Xu, Bin, and ZhongKe Shi. “An Overview on Flight Dynamics and Control Approaches for Hypersonic Vehicles.” *Science China Information Sciences*, vol. 58, no. 7, July 2015, pp. 1–19. Springer Link. [doi:10.1007/s11432-014-5273-7](https://doi.org/10.1007/s11432-014-5273-7).
