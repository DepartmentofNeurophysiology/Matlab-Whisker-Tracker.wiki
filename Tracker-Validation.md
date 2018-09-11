# Goal
The goal of MWT validation is to see to what extend the tracker produces expected results. A trace is any of the following:
* Correct - Each pixel of a trace is on the whisker, no parts of the whisker are missing (exceptions below)
* Tip missing - Each pixel of a trace is on a whisker, but a small part (max. 20%) of the whisker is missing
* Noisy ending - All pixels of the whisker are traced, but some annotations on either endpoint of the trace is marking non-whisker pixels
* False - The trace does not contain (enough) information about a whisker
# Remarks
There are special cases on the above conditions:
* The tracker is programmed to stop tracking about ~10 pixels from large shapes (mouse/setup). These shapes are often not in focus, as such their border is blurry and tracking is not reliable. Thus a trace can miss part of its base, but the trace is still correct: ![Example](https://github.com/DepartmentofNeurophysiology/Matlab-Whisker-Tracker/tree/master/Wiki/Example_1.png|alt=Example_1)



Run `verify_data`