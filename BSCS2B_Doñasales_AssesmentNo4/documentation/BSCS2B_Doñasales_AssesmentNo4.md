# Doñasales Valentin Howell A
# BCSC 2B


## Part 1 – Simulation Scenario
You will create a simple classroom participation simulation.
Each student agent has the following attributes:

|Attribute | Description
energy     | energy	ability of the student to participate
score      | score	participation score
status     | status	active or inactive

Rules
1.	Students may participate in class.
2.	When participating:
    * score increases by 1
    * energy decreases by 1
3.	When energy reaches 0, the student becomes inactive.

## Part 2 – Step 1: Create the Model
Create a new GAMA model.
Example:
model classroom_simulation
![alt text](image.png)

## Part 3 – Step 2: Define the Student Agent
Create a student species.
![alt text](image-1.png)

## Part 4 – Step 3: Add Behavior (Participation)
Students randomly participate in class.
![alt text](image-2.png)

## Part 5 – Step 4: Add Reflex for Status Update
When energy becomes 0, change the status.
![alt text](image-6.png)

## Part 6 – Step 5: Create the Environment
Add the global section.
![alt text](image-5.png)

## Part 7 – Step 6: Run the Simulation
Observe the following:
• Which students participate the most
    - From cycles 0 - 6, all of the students participated throughout the lesson and it started to have inactive student at cycle 7,
• How energy changes over time
    - The student's enegery was decreasing by 0.45 overtime which causes the students to be inactive.
• When students become inactive
    - The students started to become inactive at cycle 7 and at the cycle 20 all of the students are all inactive or exhausted.

## Screenshot of the running simulation
![alt text](<Screenshot 2026-03-20 112845.png>)

