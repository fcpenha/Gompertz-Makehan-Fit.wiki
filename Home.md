Welcome to the Gompertz-Makehan-Fit wiki!

The probability of death after t years, for an individual at year x is given by

![equation-1](http://www.sciweavers.org/tex2img.php?eq=d%5Cleft%28x%2Ct%5Cright%29%20%3D%201-%20%5Cexp%7B%20%5Cleft%5B%20-%20%5Cint_%7B0%7D%5E%7Bt%7D%20ds%20%5C%2C%5C%2C%20%5Cmu%5Cleft%28x%2Bs%5Cright%29%20%5Cright%5D%20%7D%20.&bc=White&fc=Black&im=png&fs=12&ff=arev&edit=0)

The Gompertz-Makehan law provides a rate

![equation-2](http://www.sciweavers.org/tex2img.php?eq=%5Cmu%5Cleft%28x%5Cright%29%20%3D%20%20%5Clambda%20%2B%20%5Calpha%20e%5E%7B%5Cbeta%20x%7D.&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)

Therefore,

![equation-3](http://www.sciweavers.org/tex2img.php?eq=d%5Cleft%28x%2Ct%5Cright%29%20%3D%201-%20%5Cexp%7B%20%5Cleft%5B%20-%20%5Clambda%20t%20-%20%5Cfrac%7B%5Calpha%7D%7B%5Cbeta%7D%20e%5E%7B%5Cbeta%20x%7D%20%5Cleft%28%20e%5E%7B%5Cbeta%20t%7D%20-1%20%5Cright%29%20%5Cright%5D%20%7D%20.&bc=White&fc=Black&im=png&fs=12&ff=arev&edit=0)

The usual lifetable has 1 year binning, thus we use t = 1 year in the above equation.

![](https://github.com/fcpenha/Gompertz-Makehan-Fit/blob/master/plots/plot_pop.png)

![](https://github.com/fcpenha/Gompertz-Makehan-Fit/blob/master/plots/plot_contours_alpha_beta.png)

![](https://github.com/fcpenha/Gompertz-Makehan-Fit/blob/master/plots/plot_contours_lambda_beta.png)