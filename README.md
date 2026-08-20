# Numerical Project: Fire Spatial Dynamics Modeling

This repository contains a numerical project on the mathematical modeling of fire spread in spatial domains with obstacles.

The project simulates fire-front propagation, airflow influence, aerosol particle transport, and secondary ignition sources. The main focus is on how wind and impermeable obstacles affect the shape, direction, and intensity of fire spread.

## Main Scenarios

The project considers two simulation scenarios:

* fire spread in an open field with a lake as a natural impermeable obstacle;
* aerosol and fire dynamics near a high-rise building in an urban environment.

## Numerical Models

The project combines several mathematical models:

* airflow model;
* fire-front propagation model;
* ignition and secondary fire source model;
* aerosol transport model;
* deposited particle concentration model.

## Numerical Method

The simulation workflow includes:

* defining the computational domain;
* discretizing obstacle boundaries;
* constructing the airflow field using the method of discrete singularities;
* solving the resulting linear algebraic system;
* advancing the model in time using the Euler method;
* simulating fire-front movement and aerosol transport;
* visualizing numerical results.

## What Was Done

As a numerical applied mathematics project, this work includes:

* formulation of the fire spread problem as a coupled mathematical model;
* implementation of numerical algorithms for fire-front and particle movement;
* modeling of impermeable obstacles such as a lake and a building;
* simulation of different wind directions;
* visualization and analysis of fire spread and particle deposition.

## Results

The simulations show that:

* wind strongly affects the speed and direction of fire spread;
* obstacles change the geometry of the fire front;
* aerosol particles form a plume in the wind direction;
* deposited particles help identify zones with higher pollution concentration;
* secondary ignition sources can significantly change the overall fire dynamics.

## Practical Value

The project can be useful for studying fire behavior, identifying dangerous zones, estimating pollution spread, and supporting risk assessment or emergency planning.

## Conclusion

This numerical project demonstrates how mathematical modeling and computational methods can be used to simulate complex fire-spread processes under the influence of wind, obstacles, and combustion particle transport.
