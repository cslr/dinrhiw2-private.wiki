# NOTES / BUGS / TODO

![](https://github.com/cslr/dinrhiw2-private/blob/RBM_test/src/reinforcement/cartpole2-score.png)

* RIFL_abstract2 (continuos actions and states): CartPole2 learning now works correctly and learns the problem. (TODO: try to learn more complex cart pole up-swing problem instead)

* **TODO**: implement sparse underdetermined ICA for separating EEG signal components in resonanz/whiteice

* there is now support for neural network **reinforcement learning** (RL) to try to learn in roguelike environments (calls python/minihack package). Improve RL algorithms so that it can learn to play in minihack environments. (minihack environment seems to be broken?)

* add more support for drop-out code (in RL and other places)

* **superresolution** code works now and research paper has been written. (sgrad and polyneuro3.pdf is a draft paper)

TODO: test R&D hermite polynomials as non-linearities IF they work with superreso numbers. More work to investigate how crypto breaking works with superresolutional neural networks.

* RBM code seem to be broken but runs/computes for now.


Deep learning: for a simple test problem (_test_data_residual.sh_) neural network can learn the problem with 40 layers in 10 minutes (dense residual neural network with leaky rectifier unit non-linearity), 20 layers residual neural network gives perfect results.

## Polynomial arithmetic neural network code (superreso)

Polynomial arithmetic neural network implementation is activated in _nntool_ software in tools directory using **sgrad** command and script (_test_crypto_superreso.sh_).

