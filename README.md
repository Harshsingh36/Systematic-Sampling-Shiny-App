# Sample Size Determination for Population Mean (R Shiny App)

  Overview
This R Shiny application demonstrates  sample size determination for estimating the population mean  using subgroup-based sampling.  
The app allows users to study the effect of  sampling bias, number of subgroups, cost, and time constraints  on required sample size and visually presents the  experimental design .

  Objective
To determine the  required sample size per subgroup  for estimating the population mean under:
- Given number of subgroups
- Sampling bias (proportion)
- Expected cost per subgroup
- Time required per subgroup

  Methodology
The basic sample size formula for population mean is used:

\[
n = \frac{Z^2 \sigma^2}{E^2}
\]

Where:
- \(Z = 1.96\) (95% confidence level)
- \(\sigma = 10\) (assumed population standard deviation)
- \(E = 2\) (allowable error)

The sample size is then adjusted for:
- Sampling bias
- Number of subgroups

\[
n_{final} = \frac{n(1 + \text{bias})}{k}
\]

  Inputs
-  Number of Subgroups (k) 
-  Sampling Bias (proportion) 
-  Expected Cost per Subgroup 
-  Time per Subgroup (hours) 

  Outputs
- Required sample size per subgroup
- Bar plot showing sample size allocation across subgroups (Design of Experiment)

  Features
- Interactive user interface
- Real-time sample size computation
- Graphical visualization of experimental design
- Beginner-friendly and exam-oriented implementation

  How to Run the Application

# Requirements
- R (version 4.0 or above)
- RStudio
- Packages:
```r
ins
