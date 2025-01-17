# SIR Simulation User Documentation

## Introduction
Welcome to the SIR Simulation User Documentation! This document provides guidance on using the SIR simulation tool, which models the spread of infectious diseases within a population using the Susceptible-Infectious-Recovered (SIR) model.

> The SIR model is one of the simplest and most widely used models for analyzing the spread of infectious diseases. It divides the population into three categories: susceptible (S - Susceptible), infected (I - Infectious) and recovered (R - Recovered). The model is based on the following assumptions:
> - All individuals start in the S category.
> - The infection is transmitted only from infected (I) to susceptible (S) people.
> - Those infected recover over time and move into category R.

The purpose of this simulation is to help the user better understand the mechanisms of spread of infectious diseases and evaluate the effectiveness of various measures and strategies.

## Getting Started
**Welcome to SIR simulation:** Click START button to access the simulation interface. ![image](uploads/29e1bd5fa19a6858a00d61c0475f9fb0/image.png)


## Parameters
- **Simulation name:** Type a new simulation name.
- **Total Population:** Total number of individuals in the population.
- **Infection Transmission Probability:** Likelihood of transmission from an infected to a susceptible individual.
- **Infectious period:** Time (in days) for each of infected individuals to recover.
- **Infection radius:** Choose the radius of the infection within which the disease can spread between individuals.
- **Quarantine Zone Capacity:** Capacity of designated isolation areas for infected people.
- **Public Place Capacity:** Capacity of the location where individuals gather.

| Parameters | Mandatory | Optional |
|-----------|--------------|-----------------|
| Simualtion name | &#9745;       | &#9744;          |
| Total number of people in the population | &#9745;       | &#9744;          |
| Probability of infection transmission | &#9745;       | &#9744;          |
| Time of the infectious period* | &#9744;       | &#9745;          |
| Infection radius* | &#9744;       | &#9745;          |
| Capacity of a quarantine zone | &#9744;       | &#9745;          |
| Capacity of a public places | &#9744;       | &#9745;          |

*if the user will not set up those parameters they will have the default values
![image](uploads/b6da0d780366d1242be6941ccb830303/image.png)

> For further information user can also hover all of the given parameters. Info window will appear so the user is able to find out valid values to proceed the simulation.
> ![image](uploads/13c2a08ee4bd43387131cc12192caac5/image.png)

> You won't be able to start the simulation until you type the correct values
> ![image](uploads/21351535c8408a3e344567a38e3692e3/image.png)
**Press START when you are ready to begin your SIR Simulation** :smile:
or go to Loading Page!

## Simulation Interface
- **Visual Data:** Daily counts of susceptible, infectious, and recovered individuals.
- **Parameter Dynamics:** Graphical representation of simulation parameters over time using areaChart
- **Population Movement:** Visualization of individuals' movement within the simulated environment.
- **Disease Spread:** Real-time representation of disease transmission and progression.
- **Change parameters dynamically:** Change Infectious period using slider to influence the simulation flow! You can change the Public Place and Quarantine Zone capacities to do this!
- **Save your simulation:** Press button "End&Save" to stop and save your simulation in loading page!
![image](uploads/f7f26dfa7b0ed0a99bf20edaeb68ac41/image.png)

## Loading Page Inteface
- **Saved Simulations:** Load and save simulation is not a problem for our applections. User can always reach his 5 previous simulations through the Loading page.
- **Go back button:** User can always go back to a parameters page to set up new simulation!
![image](uploads/37978aed4c66c5e88601e8aa9edbee72/image.png)

## Results of the simulation
> The influence of additional parameters on the results of the simulation: the introduction of such simulation objects as quarantine zones and public places can significantly change the course of the simulation (the disease can spread faster/slower, the number of healthy people by the end of the simulation can increase/decrease, etc.).

## Conclusion
You now have the necessary information to utilize the SIR Simulation tool effectively. Should you encounter any issues or have further inquiries, please refer to the provided support resources (GitLab or email skulaali@fel.cvut.cz).

Happy simulating!

*not the final version of the user documentation, futher navigaion (including images) will be added soon
