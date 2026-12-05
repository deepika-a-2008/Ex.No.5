# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

### DATE: 05-12-2026

### REGISTER NUMBER: 212225040058

## Aim

To study and compare different prompting techniques by applying them to
an engineering problem-solving scenario. The experiment uses an AI-Based
Smart Traffic Management System as a mini-project case study and
demonstrates how prompts can be organized into a connected workflow from
problem identification to final documentation.

The generated responses are evaluated using a common rubric based on
reasoning, correctness, completeness, and token usage.

## Explanation

### Prompting Techniques

Prompting is the process of providing instructions and context to an AI
tool to obtain a useful response. Different prompting techniques
influence how the AI understands a task and structures its answer.

The following techniques are considered in this experiment:

1.  **Zero-shot Prompting:** Asking the AI to complete a task without
    providing examples.
2.  **Few-shot Prompting:** Providing examples to demonstrate the
    expected input-output pattern.
3.  **Persona Pattern:** Assigning the AI a role, such as an experienced
    engineering project guide.
4.  **Chain-of-Thought / Step-by-Step Prompting:** Asking the AI to
    organize a solution into clear steps, checks, and concise
    justifications.
5.  **Prompt Chaining:** Dividing a complex task into smaller prompts
    and using the reviewed output of one stage as context for the next.

> Note: In this report, step-by-step explanations are used to make
> decisions auditable. The evaluation focuses on the visible explanation
> and final answer, not on private internal reasoning.

### Selected Engineering Problem: AI-Based Smart Traffic Management System

**Scenario:** Traffic congestion at busy road intersections causes
delays, fuel wastage, and increased air pollution. Traditional traffic
signals often use fixed timing and may not respond effectively to
changing traffic density.

The proposed academic prototype uses cameras or vehicle sensors and an
AI-based vehicle detection method to estimate traffic density. A
controller uses the estimated density to recommend signal timings while
following configured minimum and maximum green-time limits and
pedestrian-safety requirements.

**Target audience:** Traffic management authorities, transportation
engineers, embedded-system developers, and smart-city project teams.

### Main Objectives

-   Detect and estimate the number of vehicles on each road.
-   Classify traffic density as low, medium, or high.
-   Adjust signal timing according to traffic conditions.
-   Reduce unnecessary waiting time and congestion.
-   Include safe signal transitions and pedestrian crossing time.
-   Record traffic information for monitoring and future analysis.

**Scope and safety note:** This is an academic prototype and simulation.
Any real deployment must comply with local traffic regulations and be
tested and approved by qualified traffic engineers. AI detection must
not independently override safety interlocks, pedestrian protections, or
emergency-vehicle procedures.

------------------------------------------------------------------------

## Procedure

1.  Select an engineering problem suitable for a mini project or
    final-year project.
2.  Define the scenario, objectives, target users, and project scope.
3.  Prepare prompts using different prompting techniques for the same
    problem.
4.  Execute the prompts using the selected AI tools.
5.  Save the generated responses for comparison.
6.  Build a multi-stage prompt chain from problem identification to
    documentation.
7.  Review and verify the output at every stage before using it in the
    next prompt.
8.  Evaluate the responses using a common rubric.
9.  Compare the results and identify the most suitable prompting
    approach for each project stage.

------------------------------------------------------------------------

# Part A -- Comparing Prompting Techniques

## 1. Zero-shot Prompting

**Definition:** Zero-shot prompting asks an AI tool to perform a task
using instructions alone, without giving examples of the expected
answer.

**Prompt:**

``` text
Act as an engineering project assistant.

Design a basic AI-based Smart Traffic Management System for a
four-road intersection. The system should use cameras or vehicle
sensors to estimate traffic density and adjust traffic signal timing.

Explain:
1. The problem being solved.
2. The main system requirements.
3. The hardware and software components.
4. The system architecture.
5. The basic traffic-control algorithm.
6. Safety considerations.
7. How the prototype can be tested.

Present the answer in clearly organized sections.
Identify assumptions and do not claim performance improvements
without actual test results.
```

**Expected output:** The AI should generate an initial project design
with requirements, components, architecture, algorithm, safety
considerations, and testing suggestions without needing examples.

**Evaluation focus:** Check whether the answer covers the requested
sections and provides technically sensible suggestions.

## 2. Few-shot Prompting

**Definition:** Few-shot prompting provides a small number of examples
to guide the AI toward a particular format or decision pattern.

**Prompt:**

``` text
You are designing the decision logic for a traffic-management prototype.
Follow the examples below.

Example 1:
Input: Road A has 8 vehicles, Road B has 3 vehicles.
Output: Road A has the higher vehicle count and may receive priority,
subject to configured timing and safety rules.

Example 2:
Input: Road A has 2 vehicles, Road B has 9 vehicles.
Output: Road B has the higher vehicle count and may receive priority,
subject to configured timing and safety rules.

Example 3:
Input: Camera data is unavailable.
Output: Do not make a traffic decision using missing or invalid data.
Use the approved safe fallback procedure and notify the operator.

Now process this case:
Input: Road A has 5 vehicles, Road B has 5 vehicles,
Road C has 10 vehicles, and Road D has 2 vehicles.

Return:
1. A table of vehicle counts.
2. The road with the highest count.
3. A suggested priority decision.
4. Safety checks required before changing the signal.

Follow the input-output style shown in the examples.
Do not assume that vehicle count alone can override pedestrian
or emergency-vehicle safety rules.
```

**Expected output:** The AI should follow the examples, identify Road C
as having the highest count, and include the required safety checks.

**Evaluation focus:** Check whether the AI follows the demonstrated
format and applies the examples consistently.

## 3. Chain-of-Thought / Step-by-Step Prompting

**Definition:** This technique asks the AI to organize a complex task
into a sequence of understandable steps and provide a concise
explanation of the important checks supporting its answer.

**Prompt:**

``` text
Evaluate the following traffic-management situation using a clear,
numbered decision procedure.

Vehicle counts:
- Road A: 12 vehicles
- Road B: 5 vehicles
- Road C: 18 vehicles
- Road D: 7 vehicles

Other conditions:
- Camera status: normal
- Pedestrian crossing request: active on Road B
- Emergency-vehicle request: none
- Signal controller: available

Determine which road should be considered for the next green phase.

Show:
1. The data and conditions checked.
2. The traffic-density comparison.
3. The pedestrian-safety condition.
4. The signal-transition checks.
5. Your final recommendation and assumptions.

Do not allow vehicle count alone to override pedestrian safety.
Use a concise, auditable explanation rather than unsupported claims.
```

**Expected output:** The AI should compare vehicle counts, recognize the
active pedestrian request, and explain that the signal decision must
follow the configured pedestrian and signal-safety rules.

**Evaluation focus:** Check whether the response considers all
conditions, follows a logical sequence, and supports its final
recommendation.

## 4. Persona Pattern

**Definition:** Persona prompting assigns the AI a role or professional
perspective so that the answer is tailored to a particular task and
audience.

**Prompt:**

``` text
Act as an experienced traffic-system engineer and an academic
project mentor.

A group of engineering students wants to build an academic prototype
of an AI-based Smart Traffic Management System for a four-road
intersection.

Recommend a practical project design. Explain:
1. The hardware and software components.
2. Vehicle-detection approach.
3. Traffic-density estimation.
4. Signal-timing decision logic.
5. Safety requirements.
6. Prototype implementation plan.
7. Testing and demonstration procedure.

Explain technical terms in simple language suitable for engineering
students. Separate essential features from optional improvements.
Clearly identify assumptions and limitations.
```

**Expected output:** The AI should provide a practical engineering
explanation suitable for students and distinguish essential prototype
features from optional enhancements.

**Evaluation focus:** Check whether the answer stays relevant to the
assigned role, is understandable, and includes practical engineering
considerations.

## 5. Prompt Chaining

**Definition:** Prompt chaining divides a complex task into smaller
connected prompts. The reviewed output from one prompt is used as the
context for the next prompt.

**Prompt:**

``` text
We are developing an AI-based Smart Traffic Management System
for a four-road intersection.

Do not generate the entire project at once. Divide the project
into these stages:

1. Problem identification.
2. Requirement analysis.
3. System architecture.
4. Algorithm design.
5. Flowchart design.
6. Python prototype code.
7. Testing and validation.
8. Project documentation.

For each stage:
- State the objective.
- Generate the required output.
- List assumptions and limitations.
- Identify what must be reviewed before continuing.
- State exactly which output should be passed to the next stage.

Begin with Stage 1 only. Wait for the approved result before
proceeding to Stage 2.
```

**Expected output:** The AI should begin with problem identification and
provide a structured output that can be reviewed before the next stage.

**Evaluation focus:** Check whether the AI divides the project
correctly, preserves consistency between stages, and uses approved
earlier outputs rather than inventing new requirements.

------------------------------------------------------------------------

# Part B -- Complete Engineering Problem-Solving Prompt Chain

The following section demonstrates how prompt chaining can be used to
develop the selected mini project from its initial problem statement to
final documentation.

## Prompt Chain Overview

Problem Identification → Requirement Analysis → System Architecture →
Algorithm → Flowchart → Python Code → Testing → Documentation

## 6. Stage 1 -- Problem Identification

**Purpose:** Clearly define the engineering problem, its causes,
effects, and proposed solution.

**Prompt 1:**

``` text
Act as a project guide for an engineering mini project.

I want to develop an AI-based Smart Traffic Management System.
Traffic congestion at road intersections causes long waiting times,
fuel wastage, and pollution. Existing fixed-time traffic signals may
not adapt to changing traffic density.

Prepare a clear problem statement for this project. Include:
1. Background of the problem.
2. Main causes of traffic congestion.
3. Limitations of traditional fixed-time signals.
4. Proposed AI-based solution.
5. Project objectives.
6. Scope and limitations.

Write the answer in a format suitable for an engineering project report.
Do not claim performance improvements without test results.
```

**Expected output:** A project problem statement explaining traffic
congestion, limitations of fixed-time signals, and how AI-based vehicle
detection can help adapt signal timings.

**Output to carry forward:** Approved problem statement, objectives,
scope, and limitations.

## 7. Stage 2 -- Requirement Analysis

**Purpose:** Identify the functional and non-functional requirements,
hardware, and software needed to implement the project.

**Prompt 2:**

``` text
Using the following approved project problem statement:

[Paste the approved output from Prompt 1]

Prepare a detailed requirement analysis for an AI-based Smart Traffic
Management System.

Include:
1. Functional requirements.
2. Non-functional requirements.
3. Hardware requirements.
4. Software requirements.
5. Input and output specifications.
6. Safety and security requirements.
7. Project constraints and assumptions.

Present the requirements in a table with requirement ID,
description, and priority. Separate essential requirements
from optional features.
```

**Expected output:** Requirements such as vehicle detection,
traffic-density estimation, adaptive signal timing, signal-state
display, data storage, and safe signal transitions.

**Output to carry forward:** Finalized requirements, hardware and
software list, constraints, and assumptions.

## 8. Stage 3 -- System Architecture

**Purpose:** Define the major components of the system and explain how
they communicate.

**Prompt 3:**

``` text
Using the approved problem statement and requirement analysis:

[Paste the approved outputs from Prompts 1 and 2]

Design the system architecture for an AI-based Smart Traffic
Management System.

Include these components:
1. Camera or vehicle sensor.
2. Image-processing or vehicle-detection module.
3. Traffic-density estimation module.
4. Signal-timing decision controller.
5. Traffic signal hardware or simulator.
6. Monitoring dashboard.
7. Data storage module.

Explain the function of each component and the flow of data
between them. Identify which functions must operate locally.
Include safety interlocks, minimum and maximum green times,
yellow transitions, and pedestrian-crossing requirements.

Provide a simple architecture diagram using Mermaid syntax.
```

**Expected output:** An architecture describing the camera or sensor
layer, AI processing layer, decision-making controller, traffic signal
layer, and monitoring layer.

**Output to carry forward:** Approved architecture diagram, component
descriptions, and communication flow.

## 9. Stage 4 -- Algorithm Design

**Purpose:** Develop the step-by-step logic used to estimate traffic
density and select appropriate signal timing.

**Prompt 4:**

``` text
Based on the approved architecture and requirements:

[Paste the relevant approved outputs from Prompts 2 and 3]

Develop an algorithm for the AI-based Smart Traffic Management System.

The algorithm should:
1. Capture traffic data from each road.
2. Detect and count vehicles.
3. Estimate traffic density for each road.
4. Classify density as low, medium, or high.
5. Select a green-time duration within configured limits.
6. Handle invalid sensor readings or camera failure.
7. Ensure safe yellow and required clearance intervals.
8. Include pedestrian crossing requirements.
9. Repeat the process continuously.

Provide pseudocode and explain the algorithm step by step.
Use configurable example timing values and clearly identify
them as prototype assumptions.
```

**Expected output:** An algorithm that processes traffic information,
classifies vehicle density, allocates green time within safe limits, and
handles sensor failures.

**Output to carry forward:** Approved algorithm, pseudocode, and
configurable timing parameters.

## 10. Stage 5 -- Flowchart Design

**Purpose:** Represent the algorithm visually to understand the sequence
of operations and decision-making.

**Prompt 5:**

``` text
Using the approved algorithm:

[Paste the approved output from Prompt 4]

Create a flowchart for the AI-based Smart Traffic Management System.

Include:
1. Start and initialize the system.
2. Capture traffic data.
3. Check sensor or camera status.
4. Detect and count vehicles.
5. Classify traffic density.
6. Select signal timing.
7. Check safety conditions.
8. Execute green, yellow, and required clearance intervals.
9. Handle sensor failure safely.
10. Repeat the traffic-monitoring cycle.

Generate the flowchart using valid Mermaid flowchart syntax.
After the diagram, explain each major decision branch.
```

**Expected output:** A flowchart showing the sequence from traffic-data
collection to vehicle detection, density classification, signal control,
and continuous monitoring.

**Output to carry forward:** Verified flowchart and explanation of the
decision branches.

## 11. Stage 6 -- Python Code Generation

**Purpose:** Convert the approved algorithm into executable Python code
for a prototype simulation.

**Prompt 6:**

``` text
Using the approved requirements, architecture, algorithm,
and flowchart:

[Paste the relevant approved outputs from Prompts 2, 3, 4, and 5]

Write Python code for a prototype simulation of the
AI-based Smart Traffic Management System.

Requirements:
1. Simulate four roads at an intersection.
2. Accept or generate a vehicle count for each road.
3. Classify traffic density as low, medium, or high using
   configurable thresholds.
4. Allocate green time using configurable minimum and maximum limits.
5. Display the selected road and signal timing.
6. Include safe yellow and clearance intervals in the simulation.
7. Handle invalid input and sensor failure.
8. Keep the code modular with separate functions.
9. Add comments and sample execution.

Do not claim that the simulation directly controls real traffic lights.
Do not omit safety checks. Explain how the prototype can later
be connected to a hardware controller.
```

**Expected output:** Modular Python code that simulates traffic-density
estimation and adaptive signal timing, including input validation,
safety-related checks, and sample output.

**Output to carry forward:** Reviewed Python source code, sample
execution, and implementation notes.

## 12. Stage 7 -- Testing and Validation

**Purpose:** Verify whether the developed prototype works correctly
under normal, boundary, and failure conditions.

**Prompt 7:**

``` text
Using the Python prototype code and approved requirements:

[Paste the output from Prompt 6 and relevant approved requirements]

Prepare a testing and validation plan for the AI-based
Smart Traffic Management System.

Include test cases for:
1. Low traffic density.
2. Medium traffic density.
3. High traffic density.
4. Equal traffic density on multiple roads.
5. Invalid vehicle-count input.
6. Camera or sensor failure.
7. Minimum and maximum green-time boundaries.
8. Safe signal transitions.
9. Pedestrian-crossing requirements.
10. Repeated operation over multiple cycles.

For each test case, provide:
- Test case ID.
- Input or test condition.
- Expected output.
- Actual output (leave blank until execution).
- Pass or fail status (leave blank until execution).

Identify possible defects and suggest improvements.
Do not invent actual test results.
```

**Expected output:** A test-case table covering normal operation,
boundary conditions, invalid inputs, and sensor failures.

**Output to carry forward:** Test plan, completed test-case table,
actual execution results, and identified defects.

## 13. Stage 8 -- Project Documentation

**Purpose:** Prepare a complete project report using the outputs from
all previous stages.

**Prompt 8:**

``` text
Prepare an engineering mini-project report for the
AI-based Smart Traffic Management System using the following
approved project materials:

Problem statement:
[Paste the approved output from Prompt 1]

Requirement analysis:
[Paste the approved output from Prompt 2]

System architecture:
[Paste the approved output from Prompt 3]

Algorithm and pseudocode:
[Paste the approved output from Prompt 4]

Flowchart:
[Paste the approved output from Prompt 5]

Python implementation:
[Paste the reviewed output from Prompt 6]

Testing and validation:
[Paste the actual test results from Prompt 7]

Organize the report with these sections:
1. Title.
2. Abstract.
3. Introduction.
4. Problem statement.
5. Objectives.
6. Requirement analysis.
7. System architecture.
8. Algorithm and flowchart.
9. Implementation.
10. Testing and results.
11. Advantages and limitations.
12. Future enhancements.
13. Conclusion.

Maintain consistency across all sections. Clearly distinguish
implemented features from proposed future features. Do not invent
test results, references, or performance statistics.
```

**Expected output:** A structured engineering project report using the
verified outputs of the previous prompts.

**Final output:** Complete project documentation for the mini project.

------------------------------------------------------------------------

# Part C -- Evaluation and Comparison

## 14. Evaluation Method -- Rubric

Each AI-generated response can be evaluated using a common rubric. Each
criterion is scored from 1 to 5.

    Score Meaning
  ------- ---------------------------------------------
        1 Poor -- major errors or missing information
        2 Fair -- several weaknesses
        3 Good -- acceptable, with some gaps
        4 Very good -- mostly correct and complete
        5 Excellent -- clear, correct, and complete

### Evaluation Criteria

1.  **Reasoning:** Does the answer follow a sensible sequence, consider
    relevant conditions, and provide a clear justification?
2.  **Correctness:** Are the technical details accurate and consistent
    with the given requirements?
3.  **Completeness:** Does the response cover all the requested points
    without omitting important requirements?
4.  **Token usage:** Is the answer concise while still containing the
    necessary information? A higher score means less unnecessary text,
    not simply the shortest answer.

### Score Calculation

Total score = Reasoning + Correctness + Completeness + Token Usage.

Maximum score = 20.

## 15. Comparative Evaluation Table

Execute the same engineering task using the selected prompting
techniques. Use the same scenario and input data wherever applicable.

  ----------------------------------------------------------------------------------
  Prompting         Reasoning   Correctness   Completeness  Token usage   Total (20)
  technique               (5)           (5)            (5)          (5) 
  -------------- ------------ ------------- -------------- ------------ ------------
  Zero-shot                                                             

  Few-shot                                                              

  Step-by-step                                                          

  Persona                                                               

  Prompt                                                                
  Chaining                                                              
  ----------------------------------------------------------------------------------

**Note:** Fill in the scores after executing and reviewing the AI
responses. Do not treat blank cells as measured results.

## 16. Comparing Different AI Tools

The same prompts can be executed in at least two AI tools, such as
ChatGPT and Google Gemini. Use identical prompt text and input data for
a fair comparison.

  ---------------------------------------------------------------------------------------
  Prompting      AI tool     Reasoning   Correctness   Completeness      Token Total (20)
  technique                        (5)           (5)            (5)  usage (5) 
  -------------- --------- ----------- ------------- -------------- ---------- ----------
  Zero-shot      ChatGPT                                                       

  Zero-shot      Google                                                        
                 Gemini                                                        

  Few-shot       ChatGPT                                                       

  Few-shot       Google                                                        
                 Gemini                                                        

  Step-by-step   ChatGPT                                                       

  Step-by-step   Google                                                        
                 Gemini                                                        

  Persona        ChatGPT                                                       

  Persona        Google                                                        
                 Gemini                                                        

  Prompt         ChatGPT                                                       
  Chaining                                                                     

  Prompt         Google                                                        
  Chaining       Gemini                                                        
  ---------------------------------------------------------------------------------------

**Token usage note:** If the AI tool displays an exact token count,
record it separately and use it to assign the score consistently. If
exact token counts are unavailable, compare response length and
unnecessary repetition, and label the assessment as an estimate. Do not
claim that a shorter answer is better if it omits required information.

## 17. Observations

After executing the prompts, record the following observations:

-   Which prompting technique produced the clearest project
    requirements?
-   Which technique gave the most consistent technical explanation?
-   Which technique handled safety conditions most effectively?
-   Did examples improve the format or consistency of the output?
-   Did assigning a persona make the response more suitable for
    engineering students?
-   Did prompt chaining help maintain consistency from requirements
    through documentation?
-   Which technique used fewer unnecessary tokens while still providing
    a complete answer?

**Observation record:**

``` text
1. Best technique for requirement analysis:
2. Best technique for architecture design:
3. Best technique for algorithm explanation:
4. Best technique for code generation:
5. Best technique for testing:
6. Best technique for complete project development:
7. Main differences observed between AI tools:
```

## 18. Prompt Chaining Workflow Diagram

``` mermaid
flowchart TD
    A[Problem Identification] --> B[Requirement Analysis]
    B --> C[System Architecture]
    C --> D[Algorithm Design]
    D --> E[Flowchart Design]
    E --> F[Python Code Generation]
    F --> G[Testing and Validation]
    G --> H[Project Documentation]
    G -->|Defects found| F
    B -->|Requirements revised| C
    C -->|Architecture revised| D
```

Each stage uses the reviewed output of the previous stage. If testing
identifies a defect, the implementation is revised and tested again
before final documentation.

## 19. Advantages of Prompt Chaining

1.  **Task decomposition:** A complex engineering project is divided
    into manageable stages.
2.  **Better consistency:** Each prompt uses previously approved project
    information.
3.  **Improved review:** Individual outputs can be checked and corrected
    before proceeding.
4.  **Easy debugging:** Errors can be identified at the stage where they
    occur.
5.  **Structured development:** The workflow follows a systematic
    engineering process.
6.  **Reusable prompts:** The same prompt-chain structure can be adapted
    to other mini projects.
7.  **Better documentation:** All project stages contribute to the final
    report.

## 20. Limitations

1.  An incorrect output in an early stage can affect later stages.
2.  Long prompt chains may require more tokens and execution time.
3.  AI-generated code must be reviewed and tested before use.
4.  The AI may make assumptions when project requirements are
    incomplete.
5.  Generated diagrams and code may need manual corrections.
6.  AI-generated suggestions do not replace engineering expertise or
    safety approval.
7.  Different AI tools may produce different responses to the same
    prompt.

## Result

Different prompting techniques---Zero-shot, Few-shot, Step-by-step,
Persona Pattern, and Prompt Chaining---were studied using the AI-Based
Smart Traffic Management System as an engineering problem-solving
scenario.

A connected eight-stage prompt chain was designed, covering Problem
Identification, Requirement Analysis, System Architecture, Algorithm
Design, Flowchart Design, Python Code Generation, Testing and
Validation, and Project Documentation.

A common evaluation rubric based on reasoning, correctness,
completeness, and token usage was prepared to compare the responses
generated by different prompting techniques and AI tools. The experiment
demonstrates how suitable prompting techniques can support a structured
engineering mini-project workflow.
