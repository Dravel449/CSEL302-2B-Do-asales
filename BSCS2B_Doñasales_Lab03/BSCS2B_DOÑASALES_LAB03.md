
# Doñasales Valentin Howell A
# BSCS 2B


## Part 1 -- Pre-Lab Concept Questions
1. What is an agent in an Agent-Based Model?
    They are individual agent in a simulation acting based on a certain rule.
    It has its own species and attributes like race, age, color and more.
    We use Agent in ABM to be able to to safely simulate any phenomenon such as disasters,
    and we can make a plan base on the data.

2. What is the difference between:
    # Global Variable
        global variables are variables that are accessible from anywhere in the code, by using a global keyword inside a function. It is applied to the entire environment, rather than belonging to any individual agent.
    # Species Variable
        These variables are used to represent properties of an agent within that species like age, skin color, race, and more.
        Unlike the global variable that accessible to the entire model, species variable are restricted to its own function.
3. What does this expression mean? student mean of each.attention
    It calculate the average value of the attention of the students during the simulation, monitoring class engagement over time.
    # Student - Species
    # mean_of - calculates the average
    # each.attention - attention value of each students

4. What happens if attention continuously decreases without a break?
    Base on the csv data during the simulation, throughout the 100 cycle the student's attention level are decreasing by each cycle if there was no break during the lecture. These provided us knowledge about the student's attention level if they didn't got a proper break.

## PART 2 - Run the Base Model Step 1 Run the provided model.
Step 1 Run the provided model
Step 2
Observe:
• Student movement
• Color changes
• Monitor values
Step 3 Open the generated file: classroom_data.csv

## PART 3 - Data Observation Table
Metric                      | Value
Average Attention           | 0.80
Average Performance         | 1.0
High Attention Count        | 25
Number of Breaks Occured    | 2

## Part 4 Guided Code Analysis
Activity 1: Break Frequency
Original Code: 
if (cycle mod 30 = 0)

Task:
Change break interval to:
15 cycles

Questions:
    1. Does attention increase faster?
        The student's attention level increase much fast due to having faster interval on their breaks.
    2. Does performance grow faster?
        Each student's performance is average of 1.0, meaning their attention during the class was better than the previous cycles.
    3. Is the system more stable?
        Yes, the system was able to handle the simulation much smoother.

Activity 2: Attention Decay Rate
Original:
attention <- max(0.0, attention - 0.02);

Task 
Change decay rate to:
0.05

Observe:
    1. Does attention collapse?
        Yes, base on the csv data, the average attention of the students significantly went lower than the previous cycle and their high attention level also decrease.
    2. Does performance still improve?
        Yes but its much slower than the previous and it never went to the normal performance of 1.0.

Activity 3: Performance Growth Condition
Original:
if (attention > 0.6)

Task:
Change threshold to:
0.8

Questions:
    1. Does performance improve slower?
        Yes, the student's performance during the simulation went slower, meaning their attention level is also lower.
    2. What does this represent in real classroom settings?
        When a  student's attention level during a lecture their performance was lower than the other students due to having less attention span and breaks.

## Part 5 -- Experiment: Class Size Impact
Students | Avg Attention        | Avg performance
10       |       0.76           | 0.73
25       |       0.75           | 0.72
60       |       0.73           | 0.75
100      |       0.73           | 0.75

Analysis Question:
    1. Does increasing class size affect average attention?
        Yes, it's decreasing every time we added more students to the simulation.
    2. Does Mobility create more randomness?
        Yes, As the number of students increases, more agents are moving
    3. Is emergent behavior visible?
    Yes, emergent behavior is visible in the simulation. These patterns appear from the interaction of many students, not from a single rule controlling the whole class.

Part 6 -- Data Analysis Task(Optional Python)
Using Excell or Power Quert Editor
1. Load classroom_data.csv
2. Plot:
    Attention vs Cycle
    # ![alt text](image.png)
    Performace Vs Cycle
    # ![alt text](image-1.png)
3. Identify break cycle.
    The simulation has a break every 15 cycles
    # ![alt text](<Screenshot 2026-03-13 at 10.24.20 AM.png>)
4. Compute correlation between attention and performance.
    The computed correlation is -0.05657, indicating weak negative relationship between attention 
    and performance in the dataset.

Question:
    1. Is performance strongly dependent on attention
        No, performance is not strongly dependent on attention in this result.
        The correlation -0.05657 indicate weak relationship between the two variables.

## Part 7 -- Critical Thinking Questions
1. Why does performance only increase when attention > 0.6?
    because the model assumes that students need a minimum level of
    focus before learning can improve.

2. Is this model deterministic or stohastic?
    The students initial attention, mobility, and
    movement direction are generated using random values. Because of
    this, running the simulation multiple times may produce slightly
    different results.

3. What real-world classroom factors are missing?
    Teacher influence, student ability differences, and peer interaction.
    Each students has their own capability to learn and focus when there's a lecture.
    
4. How would peer influence affect the system?
    The student's attention span may increase or decrease base on the peer influence,
    some may focus easily or lose their focus base on the circumstances.
