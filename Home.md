# BUGS / TODO

* FIXME: residual neural networks are not supported by nnetwork::gradient_value()
* second jacobian() function not updated/buggy and try 0.1x rectified unit instead 0.01x which should be more closely linear and better optimizable but still non-linear.
* implement complex valued neural networks code in nntool??

Deep learning: for a simple test problem (_test_data_residual.sh_) neural network can learn the problem with 40 layers in 10 minutes (dense residual neural network with leaky rectifier unit non-linearity), 20 layers residual neural network gives perfect results.

RBM code is broken but computes for now.

GCC v8.* versions don't work because compiler bugs: USE GCC 9.0 or newer version.
