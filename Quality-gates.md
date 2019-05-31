
| |Warning| Error| Warning| Error| Warning| Error| Warning| Error|
|-|-|-|-|-|-|-|-|-|
| Metric <td colspan=2>Red <td colspan=2>Orange <td colspan=2>Green <td colspan=2>Blue
|Coverage                          |    |       0%|     |       0%|     20%|    |       80%|    |
|Coverage on New Code              |	|	0%|	|	0%|	20%|	|	80%|	|
|Duplicated Lines (%)              |	|	25%|	|	20%|	|	10%|	|	10%|
|Duplicated Lines on New Code (%)  |	|	30%|	|	25%|	|	20%|	|	10%|
|Maintainability Rating	           |    A|	|	A|	C|	A|	B|	|	A|
|Maintainability Rating on New Code|	|	D|	|	B|	|	A|	|	A|
|Reliability Rating                |	A|	|	A|	C|	A|	B|	|	A|
|Reliability Rating on New Code    |	|	D|	|	B|	|	A|	|	A|
|Security Rating                   |	A|	|	A|	C|	A|	B|	|	A|
|Security Rating on New Code       |	|	D|	|	B|	|	A|	|	A|
|Unit Test Success (%)             |	|	50%|	|	70%|	|	90%|	|	100%|


## How to switch between gates
* Blue - excellent code! All metrics has 'A' grade. The Blue gate uses for production code.
* Green - good code. New code has to be 'A' grade. Existing code is possible to be 'B' grade. This is default gate for development.
* Orange - Something went wrong and Green gate failed (For example SonarQube settings was changed). New code has to be 'B' grade. Existing code is possible to be 'C' grade. We can switch to the Orange  gate when the Green gate failed and we have no time to investigation, we have to release code. The maximum possible time for a project in the Orange gate is 3 days. After 3 days a project have to be moved to the Green gate.
* Red - Everything is very bad! Existing code grade is not measured, does not pay attention to errors in the existing code New code has to be 'B' grade. We can switch to the Red  gate when the Orange gate failed (critical errors were found in existing code). The maximum possible time for a project in the Orange gate is 1 day. You have stop all works and resolve all sonar Qube issues and move a project to the Orange or Gren Gate.

In all gates SonarQube show Warning message if all metrics worse than 'A' grade.