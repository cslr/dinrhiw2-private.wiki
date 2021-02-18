# BUGS / TODO

* FIXME: residual neural networks are not supported by nnetwork::gradient_value()
* implement complex valued neural networks code in nntool??

Deep learning: for a simple test problem (_test_data_residual.sh_) neural network can learn the problem with 40 layers deep neural network in 10 minutes (dense residual neural network with leaky rectifier unit non-linearity). 20 layers residual neural network gives almost perfect results.

RBM code is broken but computes for now.

GCC v8.* versions don't work because compiler bugs: USE GCC 9.0 or newer version.
