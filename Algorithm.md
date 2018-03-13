## LETKF Algorithm

1. The observation operator is applied to each ensemble member. This is performed _outside_ the LETKF library.

> ![f1]

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\mathbf{y}^{b(i)}=H\mathbf{x}^{b(i)}

2. The core LETKF algorithm can conceptually be thought of accomplishing two things, first an analysis mean is computed:

> ![f2]
>
> ![f3]
>
> ![f4]

[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\tilde{\mathbf{P}}^a=[(k-1)\mathbf{I}%2B(\mathbf{Y}^b)^T\mathbf{R}^{-1}\mathbf{Y}^b]^{-1} 
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=\bar{\mathbf{w}}^a=\tilde{\mathbf{P}}^a(\mathbf{Y}^b)^T\mathbf{R}^{-1}(\mathbf{y}^o-\bar{\mathbf{y}}^b) 
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=\bar{\mathbf{x}}^a=\bar{\mathbf{x}}^b%2B\mathbf{X}^b\bar{\mathbf{w}}^a

3. then the analysis ensemble perturbations ![f5] are calculated

> ![f6]
>
> ![f7]

[f5]: http://chart.apis.google.com/chart?cht=tx&chl=\mathbf{X}^a
[f6]: http://chart.apis.google.com/chart?cht=tx&chl=\mathbf{W}^a=[(k-1)\tilde{\mathbf{P}}^a]^{1/2}
[f7]: http://chart.apis.google.com/chart?cht=tx&chl=\mathbf{X}^a=\mathbf{X}^b\mathbf{W}^a
