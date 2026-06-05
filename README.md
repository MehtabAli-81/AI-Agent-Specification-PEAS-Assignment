
# Assignment 1: AI System Specification

Course: Introduction to Artificial Intelligence

Topic: PEAS Framework and Task Environment Analysis

Student: MEHTAB ALI | 2K23/CSE/81


## Overview
This assignment applies Russell & Norvig Chapter 2 frameworks to specify an AI agent’s operational environment.

Selected System: C - Agricultural Monitoring Drone for crop disease detection  The goal is to define PEAS, classify the task environment, and analyze key technical challenges for building such a system.
## Folder Structure
Assignment_AI/


├── README.md     
                
├── Assignment_AI.pdf - Final submission PDF      
## Tasks Completed
Task 1: 

PEAS SpecificationDefined Performance Measures, Environment, Actuators, and Sensors specific to an agricultural drone.

Avoided generic terms; used “Multispectral camera + NIR/Red Edge bands” instead of just “camera”.

Task 2: 

Environment Classification

Classified the environment across 6 dimensions from R&N Ch.2: Observable, Agents, Deterministic, Episodic, Static, Discrete. 

Each with 1-sentence justification.

Task 3: 

Critical AnalysisIdentified “Partially Observable” as the biggest engineering challenge due to canopy occlusion.  

Proposed utility function U = 0.7_Accuracy + 0.

3_CoverageRate and analyzed behavior shift if weights change.


## Key Technical Notes

Performance Metrics: Accuracy >95%, False Positive <5%, Coverage Rate, Energy Efficiency

Sensors Used: RGB camera, Multispectral camera, GPS+IMU, 

Lidar  Environment Type: Partially Observable, Stochastic, Sequential, Dynamic, Continuous Single-agent

Trade-off Analyzed: Speed vs Accuracy in disease detection.
## How to View Submission
Open Assignment1_AI_Spec.pdf for final submission

Meets all submission guidelines from assignment sheet.
## Academic Integrity Note
All PEAS definitions and environment justifications are original work based on course concepts. AI was used only for formatting and structuring, as allowed per guidelines.
## To submit:
 Email only Assignment1_AI_Spec.pdf as per instructions.