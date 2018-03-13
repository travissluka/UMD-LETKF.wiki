[falpha]: http://chart.apis.google.com/chart?cht=tx&chl=\alpha

Description of inflation types available by default:

### Constant multiplicative ###

> ![f1]

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\mathbf{X}^{'a}_i\leftarrow\alpha\mathbf{X}^{'a}_i


### Relaxation to prior spread (RTPS)  ###
A purely multiplicative inflation that increases the ensemble standard deviation of the analysis some percentage, ![falpha], back towards the background ensemble standard deviation.

> ![f2]

[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\mathbf{X}^{'a}_i\leftarrow\mathbf{X}^{'a}_i\left(\alpha\frac{\sigma^b-\sigma^a}{\sigma^a}%2B1\right)

_Whitaker, J. & T. Hamil, (2015). Evaluating Methods to Account for System Errors in Ensemble Data Assimilation. Monthly Weather Review, 140(9), 3078-3089.[http://doi.org/10.1175/MWR-D-11-00276.1](http://doi.org/10.1175/MWR-D-11-00276.1)_


### Relaxation to prior pertubations (RTPP) ###
Relaxes the analysis perturbations a percentage, ![falpha], of the way back toward the background pertubations. This effectively results in a combination of both additive and multiplicative inflation. However, the range of values for ![falpha] that work well are likely to be smaller than for RTPS

> ![f3]

[f3]: http://chart.apis.google.com/chart?cht=tx&chl=\mathbf{x}^{'a}_i\leftarrow\left(1-\alpha\right)\mathbf{x}^{'a}_i%2B\alpha\mathbf{x}^{'b}_i

_Zhang, F., C. Snyder, & J. Sun, (2014). Impacts of initial estimate and observation availability on convective-scale data assimilation with an ensemble Kalman filter. Monthly Weather Review, 131, 1238-1253._