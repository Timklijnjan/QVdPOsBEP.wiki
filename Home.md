The QVdPOsBEP directory contains the code created for "Synchronisation along quantum trajectories of three coupled VdP". It consists of multiple python files, which either simulate or perform calculations on systems of classical or quantum Van der Pol oscillators (CVdPOs or QVdPOs).

# Classical oscillators


# Quantum oscillators
Monte Carlo simulations were performed for a system of two coupled QVdPOs, three all-to-all coupled QVdPOs and three chain coupled QVdPOs.
## Two QVdPOs
Simulations of the system were done with the code in [wavescalc.py](https://github.com/Timklijnjan/QVdPOsBEP/blob/master/wavescalc.py). This simulates based on a stochastic Schrödinger equation for a system with Hamiltonian H and Lindblad operators L. Files produced by this were then used in several calculations with the files: [3ab.py](https://github.com/Timklijnjan/QVdPOsBEP/blob/master/3ab.py), [4ab.py](https://github.com/Timklijnjan/QVdPOsBEP/blob/master/4ab.py), [4c.py](https://github.com/Timklijnjan/QVdPOsBEP/blob/master/4c.py), [4d.py](https://github.com/Timklijnjan/QVdPOsBEP/blob/master/4d.py),[5a.py](https://github.com/Timklijnjan/QVdPOsBEP/blob/master/5a.py),[5bcalc.py](https://github.com/Timklijnjan/QVdPOsBEP/blob/master/5bcalc.py) and [VvarscalcMonteCarlo.py](https://github.com/Timklijnjan/QVdPOsBEP/blob/master/VvarscalcMonteCarlo.py). Each of these files contains a calculation part and a visualisation part, those can be run consecutively within one go or the visualisation part can first be commented to just obtain and save the calculations. The calculations can later be loaded and with the calculation part commented adjustments to the produced figures can easily be made.

## Three all-to-all coupled QVdPOs
Simulations of the system were done with the code in [wavescalc3.py](https://github.com/Timklijnjan/QVdPOsBEP/blob/master/wavescalc3.py), which works in a similar fashion as what was stated for the two QVdPOs. Calculations were performed with: [4ab3.py](https://github.com/Timklijnjan/QVdPOsBEP/blob/master/4ab3.py), [4c3.py](https://github.com/Timklijnjan/QVdPOsBEP/blob/master/4c3.py), [4d3.py](https://github.com/Timklijnjan/QVdPOsBEP/blob/master/4d3.py).

## Three chain coupled QVdPOs
Simulations of the system were done with the code in [wavescalc3circ.py](https://github.com/Timklijnjan/QVdPOsBEP/blob/master/wavescalc3circ.py), which works in a similar fashion as what was stated for the two QVdPOs. Calculations were performed with: [4ab3circ.py](https://github.com/Timklijnjan/QVdPOsBEP/blob/master/4ab3circ.py), [4c3circ.py](https://github.com/Timklijnjan/QVdPOsBEP/blob/master/4c3circ.py), [4d3circ.py](https://github.com/Timklijnjan/QVdPOsBEP/blob/master/4d3circ.py).
