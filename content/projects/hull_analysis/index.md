---
title: "ANSYS Drag Force Analysis"
date: 2025-01-02
weight: 6
draft: false
summary: "Carnegie Mellon Solar Racing Hull Drag Analysis"
homeImages:
  - solidworks_model.png
  - mesh_refinement.png
  - results.png
tags: ["CFD", "ANSYS", "PyFluent"]
---

## Overview

CFD analysis of Carnegie Mellon Solar Racing boat hull at expected competition speeds. 

## Problem

As part of a larger project to optimize energy management in the system and coordinate solar panel input energy, with electric motor and drag force, we needed drag values for the hull in order to inform our decisions. As part of the propulsion sub-team I was in charge of doing the CFD simulation using ANSYS Fluent. 

## Process

The initial CAD design outlines the following hull dimensions:
- Length: 18 feet 
- Width: 3–4 feet 
- Height: 3 feet 

![Solidworks CAD model](images/solidworks_model.png)

Import Solidwords CAD Model to ANSYS Discover for preprocessing. 

![Prepare the fluid domain](images/ansys_import_1.png)

Prepare the fluid domain 

![Fluid Domain Side View](images/ansys_fluid_domain.png)

The mesh was then refined around the hull to ensure simulation accuracy. 

![Mesh refinement around the hull](images/mesh_refinement.png)

## Results

Hull drag force (N) increase exponentially with an equation of best fit of $239 * 1.106^{x}$

![Hull Drag Force Results](images/results.png)
