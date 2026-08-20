# Numerical Project: Mathematical Modeling of Fire Spatial Dynamics

## Overview

This repository contains a numerical project focused on the mathematical modeling and simulation of fire spatial dynamics.

The project investigates how fire spreads in different environments under the influence of wind, obstacles, aerosol transport, and secondary ignition sources. The main goal is to construct and analyze coupled numerical models that describe fire-front propagation, airflow behavior, and the transport of combustion particles.

Two main scenarios are considered:

1. Fire spread in an open field with a lake as a natural impermeable obstacle.
2. Fire and aerosol transport in an urbanized environment near a high-rise building.

The project combines mathematical modeling, numerical algorithms, computational simulation, and visualization of results.

## Project Aim

The aim of this numerical project is to construct and investigate mathematical models of fire spread in realistic spatial conditions.

The project studies how different factors affect fire dynamics, including:

* wind speed and wind direction;
* natural and artificial obstacles;
* geometry of the computational domain;
* transport of hot aerosol particles;
* deposition of combustion products;
* formation of secondary ignition sources.

## Mathematical Models

The project uses a system of interconnected mathematical models:

* stationary airflow model;
* non-stationary airflow model;
* fire-front propagation model;
* fire ignition and spread model;
* aerosol transport model.

These models are combined into one coupled simulation framework in order to describe the interaction between airflow, fire propagation, obstacles, and combustion particles.

## Numerical Approach

The numerical solution is based on the following main steps:

1. Define the computational domain.
2. Discretize the domain and obstacle boundaries.
3. Construct the airflow field using the method of discrete singularities.
4. Solve the resulting system of linear algebraic equations.
5. Advance the model in time using the Euler method.
6. Simulate fire-front propagation.
7. Apply obstacle constraints.
8. Generate secondary ignition sources.
9. Visualize and analyze the simulation results.

As an applied mathematics project, the work focuses on transforming a real physical process into a mathematical model, then into a numerical algorithm and computational simulation.

## What Was Done

In this project, the fire spread problem was formulated as a system of mathematical and numerical models.

The main work included:

* formulation of mathematical models for airflow, fire-front motion, aerosol transport, obstacles, and secondary ignition;
* construction of coupled models for different types of environments;
* implementation of numerical algorithms for fire-front movement and particle transport;
* simulation of fire spread under different wind conditions;
* modeling of impermeable obstacles such as a lake and a high-rise building;
* analysis of how obstacles change the shape and direction of fire propagation;
* visualization of fire dynamics and deposited particle concentration.

## Simulation Scenarios

### 1. Fire Spread in a Field with a Lake

The first scenario considers fire spread in an open field with a lake acting as a natural impermeable obstacle.

Without wind, the fire front spreads almost symmetrically from the initial ignition source. The lake blocks the propagation, so the fire front moves around it instead of passing through it.

With wind, the fire front becomes elongated in the wind direction. The lake changes the geometry of the spread and creates regions where the fire propagation is slowed down or redirected.

### 2. Aerosol Transport Around a High-Rise Building

The second scenario considers the transport of combustion particles near a high-rise building.

The building is modeled as an impermeable obstacle. As a result, the airflow and aerosol particles move around the building. This changes the spatial distribution of pollution and creates areas with higher concentration of deposited combustion products.

### 3. General Fire Spread Model

The general model combines wind influence, obstacles, aerosol transport, and secondary ignition sources.

This makes the simulation closer to real fire-spread conditions, where hot particles or sparks can be transported by the wind and create new ignition zones.

## Results

The numerical experiments show that wind and obstacles have a significant influence on fire dynamics.

The main observations are:

* wind changes the shape and speed of the fire front;
* fire spreads faster in the wind direction;
* impermeable obstacles force the fire front and airflow to move around them;
* obstacles such as lakes and buildings significantly affect the geometry of fire propagation;
* aerosol particles form a plume in the direction of airflow;
* deposited particle concentration helps identify potentially dangerous pollution zones;
* secondary ignition sources can strongly change the overall fire-spread pattern.

## Scientific and Practical Value

The novelty of the project is the combination of several processes into one coupled numerical model:

* airflow;
* fire-front propagation;
* aerosol transport;
* obstacle influence;
* secondary ignition sources.

The practical value of the model is that it can be used for:

* predicting dangerous fire-spread zones;
* analyzing the influence of wind and obstacles;
* estimating pollution distribution;
* identifying areas with increased concentration of combustion products;
* supporting risk assessment;
* emergency planning;
* environmental monitoring;
* urban safety analysis.

## Technologies and Methods

The project is based on numerical modeling and computational simulation methods, including:

* mathematical modeling of physical processes;
* boundary discretization;
* method of discrete singularities;
* numerical solution of linear algebraic systems;
* Euler time-stepping method;
* fire-front propagation algorithms;
* particle transport simulation;
* visualization of numerical results.

## Conclusion

This numerical project demonstrates how applied mathematics can be used to model complex fire-spread processes.

The project transforms a real-world physical problem into a system of mathematical models, develops numerical algorithms for simulation, and analyzes the influence of wind, obstacles, aerosol transport, and secondary ignition sources on fire dynamics.

The proposed modeling approach can be useful for further research in fire safety, environmental monitoring, risk assessment, and emergency response planning.
