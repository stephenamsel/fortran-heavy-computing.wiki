# Paramesh-based Finite Element Simulator

This project is to improve upon existing FE simulator engines in order to make precise forecasting of complex systems more feasible. FE is vital to this purpose in Big Data scenarios because the Fluid Approximation for which these systems are written is exactly equivalent to the Infinite Data approximation.

Currently, the simulator improves upon the Paramesh engine by running a Crank-Nicholson algorithm using the HYPRE library in Fortran rather than just a straight Forward Euler algorithm. This allows stability at much larger time-steps while maintaining accuracy and precision, cutting the number of steps necessary for the evolution of a system over time. Also, only the deviations between the simulator and the standard Paramesh engine are included.

After another few additions, I intend to include the entire program in the repository.