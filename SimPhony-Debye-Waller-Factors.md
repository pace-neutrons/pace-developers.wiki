To calculate the structure factor SimPhony uses the following:

<p><img align="center" src="http://chart.apis.google.com/chart?cht=tx&chl=S(Q,{\nu})={\mid}F(Q,{\nu}){\mid}^{2}(n_{\nu}%2B\frac{1}{2}\pm\frac{1}{2})\delta({\omega}\mp{\omega}(q,\nu))"</p>

<p><img align="center" src="http://chart.apis.google.com/chart?cht=tx&chl=F(Q,{\nu})=\frac{b_{\kappa}}{M_{\kappa}^{1/2}\omega(q,{\nu})^{1/2}}Q{\cdot}e(q,\nu,\kappa)e^{Q{\cdot}R_{\kappa}}e^{-W}"</p>

In more detail, the Debye-Waller factor is (working in atomic units so hbars have been dropped):  

<p><img align="center" src="http://chart.apis.google.com/chart?cht=tx&chl=e^{{\sum_{\alpha\beta}}{\frac{{W_{\alpha\beta}^{\kappa}}Q_{\alpha}Q_{\beta}}{2}}}"></p>


<p><img align="center" src="http://chart.apis.google.com/chart?cht=tx&chl=W_{\alpha\beta}^{\kappa}=\frac{1}{2N_qM_{\kappa}}{\sum_{BZ}\frac{e_{\alpha}(q,\nu,\kappa)e_{\beta}^{*}(q,\nu,\kappa)}{\omega(q,{\nu})}coth(\frac{\omega(q,{\nu})}{2k_BT})"></p>

Where ![alpha], ![beta] run over the 3 Cartesian directions, ![kappa] runs over atoms, and ![nu] runs over branches. ![bk] is the coherent scattering length, ![rk] is the atomic position, ![nq] is the number of q-points in the Brillouin Zone sum, ![mk] is the mass of each atom, ![evec] are the eigenvectors, ![w] are the frequencies and T is the temperature.

[nu]: http://chart.apis.google.com/chart?cht=tx&chl={\nu}
[kappa]: http://chart.apis.google.com/chart?cht=tx&chl={\kappa}
[alpha]: http://chart.apis.google.com/chart?cht=tx&chl={\alpha}
[beta]: http://chart.apis.google.com/chart?cht=tx&chl={\beta}
[nq]: http://chart.apis.google.com/chart?cht=tx&chl={N_q}
[mk]: http://chart.apis.google.com/chart?cht=tx&chl={M_{\kappa}}
[evec]: http://chart.apis.google.com/chart?cht=tx&chl={e(q,\nu,\kappa)}
[w]: http://chart.apis.google.com/chart?cht=tx&chl={w(q,\nu)}
[bk]: http://chart.apis.google.com/chart?cht=tx&chl={b_{\kappa}}
[rk]: http://chart.apis.google.com/chart?cht=tx&chl={R_{\kappa}}

To test the convergence of the Debye-Waller factor with different BZ sampling, I calculated the structure factor for a 20x20x20 Monkhorst-Pack grid between -5 and 5 (I wanted to also try points outside the first BZ) with and without the DW factor. I took the mean percentage difference between the structure factor with and without the DW factor for different DW grids. In theory, if the BZ sampling has been sufficient this value should plateau as finer grids should give the same answer. The percentage difference for different materials can be seen in the following figure:

![](images/simphony-benchmarking/all_log.png)

This is surprising, the DW factors for Graphite and Nb are clearly not converged even on a 15^3 grid. They also heavily depend on whether N is even or odd. (It's also strange that the average % difference for lzo is in the thousands, this is because at specific branches at specific q-points where the intensity is small, the intensity actually increases with application of the DW factor due to there being a slightly different cancellation between large numbers when adding up the branches, resulting in the intensity being orders of magnitude bigger, increasing the mean. These magnified intensities are still orders of magnitude below the other intensities though so I don't think it's anything to worry about).  

I then calculated e^-W term for each atom (assuming Q=[1.0, 1.0, 1.0] for simplicity) and plotted these to check. It shows a similar picture:

![](images/simphony-benchmarking/expw_convergence.png)

For Graphite and Nb I extended this out to 50^3:

![](images/simphony-benchmarking/expw_convergence_fine.png)

Surprisingly even with a 50x50x50 grid Nb and Graphite are barely only constrained to within 1%. This could be due to LZO and Quartz having much flatter bandstructures than Nb and Graphite. Sample bandstructures below:

![](images/simphony-benchmarking/lzo_disp.png)

![](images/simphony-benchmarking/quartz_disp.png)

![](images/simphony-benchmarking/graphite_disp.png)

![](images/simphony-benchmarking/nb_disp.png)

Careful consideration of the DW grid needed for different materials might be required..