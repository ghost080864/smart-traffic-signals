# Smart Traffic Signals: RL + Ambulance Preemption

## 🚑 [Live Demo: open the simulator](https://ghost080864.github.io/smart-traffic-signals/)

[![Live Demo](https://img.shields.io/badge/Live-Demo-16a34a?style=for-the-badge)](https://ghost080864.github.io/smart-traffic-signals/)

A browser simulator of an adaptive traffic-signal system that gives emergency vehicles a green corridor. Single file, no dependencies: open `index.html`.

## Features
- **Reinforcement learning:** a Q-learning agent decides when each junction switches phase. Reward is fewer waiting cars.
- **Computer-vision detection (simulated):** a junction detects an approaching ambulance about 200 px ahead.
- **OS-style preemption:** detection interrupts the normal signal cycle and forces green for the ambulance.
- **MQTT green corridor (simulated):** the detecting junction publishes to downstream junctions so they open green in advance.
- **Safe-timer fallback:** if the network is down, every junction switches to a fixed safe timer.

## How to use
1. Tap **Train the RL agent** and wait for 100%.
2. Turn **Preemption** off, tap **Send ambulance**, note the time. Turn it on and repeat.
3. Toggle **Network: DOWN** to see the fallback.

## Tech
HTML, CSS, JavaScript (Canvas). Tabular Q-learning (alpha 0.2, gamma 0.9, epsilon-greedy).

## Future work
Python version with YOLO ambulance detection, a real MQTT broker (Mosquitto), and SUMO as the traffic simulator.
