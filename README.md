# AI Flappy Bird

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-2E7D32?style=for-the-badge&logo=python&logoColor=white)
![NEAT-Python](https://img.shields.io/badge/NEAT--Python-7C3AED?style=for-the-badge)
![Neuroevolution](https://img.shields.io/badge/Neuroevolution-F59E0B?style=for-the-badge)

An AI that teaches itself to play Flappy Bird using **NEAT** (NeuroEvolution of Augmenting Topologies). There is no training data and no hand-written strategy: a population of birds plays, the better ones reproduce, and the next generation improves.

![AI playing Flappy Bird](demo.gif)

---

## 🚀 How to run

```bash
pip install neat-python==0.92 pygame
python main.py
```

Run it from the project folder so the images load. Version 0.92 of `neat-python` is pinned because the included config file doesn't work with 2.0.

A window opens and training starts. The top of the screen shows the generation and score, and the terminal prints statistics for each generation.

---

## 🧠 How it works

Each bird has its own neural network.

| | |
|---|---|
| **Inputs (3)** | Bird's height, vertical distance to the top pipe's edge, vertical distance to the bottom pipe's edge |
| **Output (1)** | Jump if the value is above 0.5 |
| **Activation** | tanh |
| **Starting network** | Inputs connected directly to the output, no hidden neurons |

NEAT evolves both the **weights** and the **structure** of the networks, so neurons and connections can be added or removed over time.

### Fitness

| Event | Fitness |
|---|---|
| Each frame survived | +0.1 |
| Each pipe passed | +5 |
| Hitting a pipe | −1 |

### Evolution

1. Start with 50 random networks.
2. All birds play at the same time until every one has died.
3. NEAT groups similar networks into species.
4. The best ones are kept, crossed over and mutated.
5. Repeat for up to 50 generations, or until a generation's best fitness reaches 100.

---

## 🛠️ Tech Stack

- **Python**
- **Pygame**: game environment, rendering and collision detection
- **NEAT-Python**: neural networks and the evolutionary algorithm

---

## 📁 Project structure

```text
├── main.py                   Game and training loop
├── config-feedforward.txt    NEAT settings
└── imgs/                     Bird, pipe, base and background images
```

---

## 🔮 Future improvements

- Save the best network and replay it without retraining
- Add the bird's velocity as an input
- Plot fitness across generations
- Make birds die when they touch the ground
