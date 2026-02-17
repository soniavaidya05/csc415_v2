# PPO Code Reproduction Using CleanRL

This repository is a modified clone of the CleanRL repository. It was used to reproduce and analyze the performance of Proximal Policy Optimization (PPO) as described in:

Schulman, J., Wolski, F., Dhariwal, P., Radford, A., and Klimov, O. (2017).  
Proximal Policy Optimization Algorithms.

---

## About CleanRL

CleanRL is a research-oriented deep reinforcement learning library that provides single-file implementations of popular algorithms. Each implementation contains all major algorithmic components in a single script to emphasize transparency and reproducibility.

Key features include:

- Single-file implementations  
- Benchmarking across multiple environments  
- TensorBoard logging  
- Reproducibility through seeding  
- Experiment tracking with Weights and Biases  
- Cloud and Docker integration  

Original repository: https://github.com/vwxyzjn/cleanrl

---

## Project Scope

This repository focuses on:

- Reproducing PPO performance using CleanRL  
- Running controlled experiments on continuous control environments  
- Evaluating the effect of PPO clipping coefficients and optimization settings  
- Comparing reproduced results with those reported in the original paper  

Experiments were conducted using `cleanrl/ppo_continuous_action.py`.

---

## Requirements

- Python >= 3.7.1, < 3.11  
- macOS or Linux  
- Homebrew (for macOS installation)  
- MuJoCo-compatible environments  

---

## Setup Instructions

### 1. Install Python 3.10

```bash
brew install python@3.10
```

### 2. Create and Activate Virtual Environment

```bash
python3.10 -m venv ppo_venv
source ppo_venv/bin/activate
```

### 3. Upgrade Build Tools

```bash
python -m pip install -U pip setuptools wheel
```

### 4. Install Dependencies

```bash
python -m pip install -r requirements/requirements.txt
```

### 5. Install CleanRL in Editable Mode

```bash
python -m pip install -e .
```

---

## Running PPO Experiments

Example command for continuous control (Hopper-v4):

```bash
python cleanrl/ppo_continuous_action.py \
  --env-id Hopper-v4 \
  --total-timesteps 200000 \
  --learning-rate 3e-4 \
  --gamma 0.99 \
  --gae-lambda 0.95 \
  --clip-coef 0.2 \
  --num-envs 1 \
  --num-steps 2048 \
  --update-epochs 10 \
  --num-minibatches 32 \
  --seed 1
```

This configuration was used to reproduce PPO learning curves.

---

## Monitoring Training

Training logs are saved in the `runs/` directory.

To visualize results:

```bash
tensorboard --logdir runs
```

Then open:

```
http://localhost:6006
```

in your browser.

---

## TensorBoard Setup (macOS / Virtual Environment)

### Troubleshooting

If TensorBoard fails to launch due to missing `pkg_resources` or PATH conflicts, ensure it is installed inside the virtual environment and run it using the Python module entry point.

### Install TensorBoard Inside the Virtual Environment

```bash
python -m pip install -U setuptools tensorboard
```

### Run TensorBoard via Python

```bash
python -m tensorboard.main --logdir runs
```

### Notes

The main issue was that the system was using a global Python 3.12 installation (via pyenv) where `tensorboard` was missing `pkg_resources`. Running TensorBoard through the virtual environment’s Python interpreter resolves this dependency mismatch.

---

## Citation

### CleanRL

```bibtex
@article{huang2022cleanrl,
  author  = {Shengyi Huang and Rousslan Fernand Julien Dossa and Chang Ye and Jeff Braga and Dipam Chakraborty and Kinal Mehta and João G.M. Araújo},
  title   = {CleanRL: High-quality Single-file Implementations of Deep Reinforcement Learning Algorithms},
  journal = {Journal of Machine Learning Research},
  year    = {2022},
  volume  = {23},
  number  = {274},
  pages   = {1--18}
}
```

### PPO

```bibtex
@article{schulman2017ppo,
  title={Proximal Policy Optimization Algorithms},
  author={Schulman, John and Wolski, Filip and Dhariwal, Prafulla and Radford, Alec and Klimov, Oleg},
  journal={arXiv preprint arXiv:1707.06347},
  year={2017}
}
```

---

## Acknowledgements

This project builds on the CleanRL framework and its community contributions. We thank the CleanRL authors and contributors for providing reproducible reference implementations.

---

## License

This repository follows the same license as the original CleanRL project. See the LICENSE file for details.

---

## Disclaimer

This repository is intended for academic reproduction and analysis. It is not an official implementation of PPO and is not affiliated with the original authors. This README was drafted with the assistance of ChatGPT and Gemini.

