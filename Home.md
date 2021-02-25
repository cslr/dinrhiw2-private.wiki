# BUGS / TODO

* FIXME: dropout in NNGradDescent crashes with floating point exception (in deep learning mode)

Deep learning: for a simple test problem (_test_data_residual.sh_) neural network can learn the problem with 40 layers in 10 minutes (dense residual neural network with leaky rectifier unit non-linearity), 20 layers residual neural network gives perfect results.

RBM code is broken but computes for now.

GCC v8.* versions don't work because compiler bugs: USE GCC 9.0 or newer version.
