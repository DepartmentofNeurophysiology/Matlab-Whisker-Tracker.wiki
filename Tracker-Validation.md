# Goal
The goal of MWT validation is to see to what extend the tracker produces expected results. 

* [Data Evaluation](#data-evaluation)
* [Evaluation definitions](#evaluation-definitions)
* [Remarks](#remarks)
* [Display results](#display-results)

# Data Evaluation
To evaluate tracker performance follow the steps below:
<p align="center">
[[Images/verGUI.png]]
</p>
````
run `verify_data`
select a '#_compiled.mat' file 
for each displayed trace the question, is the trace correct? should be answered:
   - no -> Select 'no'
   - yes -> Artefacts? - no -> Select 'yes'
                       - yes -> Select type of artefact (Tip missing or noisy ending), Select 'yes'
````
After evaluating a frame, the results are automatically saved in a '#_Evaluation.mat' file. When quitting during a sessions, the button 'quit' can be used. On startup of evaluation on the same video, a dialog will ask whether to continue with the previous session or not (answer with capital Y for yes).

# Evaluation definitions
A trace is any of the following:
* Correct - Each pixel of a trace is on the whisker, no parts of the whisker are missing (exceptions below)
<p align="center"><img src="./Images/im7.png" width="400"></p>


* Tip missing - Each pixel of a trace is on a whisker, but a small part (more than ~20 pxl (see remarks) but less than ~30%) of the whisker is missing

<p align="center"><img src="./Images/im8.png" width="400"></p>

* Noisy ending - All pixels of the whisker are traced, but some annotations on either endpoint of the trace is marking non-whisker pixels

<p align="center"><img src="./Images/im9.png" width="400"></p>


* False - The trace does not contain (enough) information about a whisker. This is the case if the trace is not on a whisker at all, if too many faulty pixels are traced, or too few pixels are traced:
<p align="center">
<figure><img src="./Images/im12.png" width="300"></figure>
<figure><img src="./Images/im11.png" width="300"></figure>
<figure><img src="./Images/im10.png" width="300"></figure>
</p>

# Remarks
There are special cases on the above conditions:
* The tracker is programmed to stop tracking about ~10 pixels from large shapes (mouse/setup). These shapes are often not in focus, as such their border is blurry and tracking is not reliable. Thus a trace can miss part of its base or tip, but the trace is still correct: 


<p align="center"><img src="./Images/im2.png" width="400"></p>

* When part of the whisker is covered, for instance by the platform or headstage, but the visible part of the trace is fully tracked, it counts as correct:


<p align="center"><img src="./Images/im5.png" width="400"></p>

* Whiskers are blurred at the tip, either due to motion or being out of the focal range. When it becomes uncertain what pixels are the backbone of the trace, the tracker should not continue tracking. Thus small blurred tips are notated as 'correct' (typically up to 20pixels are allowed):

<p align="center"><img src="./Images/im6.png" width="400"></p>


# Display results
The function `printEval` will display the results from evaluations as saved in the '#_Evaluation.mat' files. Usage:

To display information for individual evaluation files saved in a path '~/Videopath':
<p align="center">
`printEval('disp','ALL','path','~/Videopath')`
</p>
To display only the average over all videos:
<p align="center">
`printEval('disp','TOTAL','path','~/Videopath')`
</p>

