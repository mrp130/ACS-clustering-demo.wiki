The algorithm initialization can be found at the top statements of main.m file. Initialization consists of:
* seeder value for random activities in **rng** function call
* data for clustering in **sample** variable
* parameters:
   * cluster size in **n_cluster** variable
   * initialization tao (t<sub>0</sub>) in **init_tao** variable
   * Evaporation rate(&rho;) in **rho** variable
   * ant size in **ant_quantity** variable
   * maximum number of iterations in **max_cycle** variable
   * probability threshold (p<sub>ls</sub>) in **pls** variable
   * probability threshold for maximum trail (q<sub>0</sub>) in **p1s** variable
   * number of ants taken as best ants in **best_quantity** variable
   