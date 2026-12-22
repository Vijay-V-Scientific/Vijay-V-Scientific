# Hi, I'm Vijay 👋

**AI & Robotics researcher** — Machine learning · Computer vision · Reinforcement learning · Robotics simulation (MuJoCo, NVIDIA Isaac Sim)

I build the layer between simulation and hardware: control algorithms validated in randomised simulation, then transferred to real robots.

## What I'm working on

- **[LitSim](https://github.com/Vijay-V-Scientific/litsim)** — a *light* MuJoCo simulation, control and task layer for robotics research. A few hundred readable lines around the same engine as the big simulators: real physics, LQR/iLQR/damped-least-squares IK, gym-style tasks, a browser viewer, and serial drivers — on a laptop, headless, no GPU. The controller you design in simulation is the one that runs on hardware.
- **Sim-to-real experiment series** (LitSim on randomised worlds):
  - [lit-nav](https://github.com/Vijay-V-Scientific/lit-nav) — mobile base: LIDAR localisation makes the map *clear* (6 cm vs 19 cm error) and docking **12/12** vs dead-reckoning 3/12
  - [lit-arm](https://github.com/Vijay-V-Scientific/lit-arm) — UR5e pick-and-place: closed-loop **16/16** vs 0/16 open-loop across randomised hardware
  - [lit-g1](https://github.com/Vijay-V-Scientific/lit-g1) — Unitree g1 humanoid: randomised worlds select the control law — gravity feedforward holds **17/17**, naive joint PD topples 0/17
  - [lit-go2](https://github.com/Vijay-V-Scientific/lit-go2) — Unitree go2 quadruped: balance controller holds a crouch **16/16** vs 1/16 open-loop
  - [lit-skydio](https://github.com/Vijay-V-Scientific/lit-skydio) — Skydio x2 quadrotor: hover + gust rejection **16/16** closed-loop vs 0/16 open-loop
- **[HEARTH](https://github.com/Vijay-V-Scientific/hearth)** — humanoid embodied agent for real-world task handling (Isaac Sim-trained, spoken natural-language tasks)
- **[V-Scientific](https://very-scientific.com)** — my lab and the [V-Scientific API](https://github.com/Vijay-V-Scientific/vscientific-api): image, QR, CSV, text and data utilities with credit-metered billing (Cloudflare Workers + D1)

## Stack

Python · MuJoCo · ROS 2 · Gazebo · NVIDIA Isaac Sim · PyTorch · NumPy · Cloudflare Workers

## Contact

📧 [vijay.v.scientific@gmail.com](mailto:vijay.v.scientific@gmail.com) · [very-scientific.com](https://very-scientific.com)
