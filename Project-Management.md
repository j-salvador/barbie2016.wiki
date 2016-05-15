#Project management#

## Inital Plan##
The initial plan followed the waterfall project management method
Tasks
|Task Symbol | Task Name | Predecessor | 
|-------|-------|-------|
| A | Planning | n/a |
| B | Hardware Prototype | A |
| B2| Hardware/Design | A |
| C | 1st Quadrant | B |
| D | Design/Software Changes | C |
| E | 2nd Quadrant | B |
| F | Design/Software Changes | F |
| G | 3rd Quadrant | B |
| H | Design/Software Changes | G |
| I | 4th Quadrant | B |
| J | Design/Software Changes | I |
| K | Review | D, F, H |
| L | Report Writing | A |
| M | Finish | B2, K, L 
 

[insert waterfall flowchart model]

The waterfall model relies on the previous task being finished before starting the next. This means that one task that takes longer than expected can set the entire project finish time back. It also means that we could not work on more than 
one task at once, so we were not maximizing our resources (team members work loads).

An example of this would be our design phase. We were waiting for the finished design before implementing our software to the RPi. This meant that we couldn't test our code to progress through the quadrants. In order to solve this we used aspects of the agile methodology. 


## Revised Plan ##
This revised plan used the agile methodology for project managment:

[Gantt Chart](http://imgur.com/5E4PTEv)

The agile methodology focuses on producing small chunks of work. It focuses on results, rather than following a step by step "recipe". The benefit of this, is that we can work on multiple parts of the AVC at once rather than following each step through to completion before undertaking the next. It also means that we see tangible results quicker. 

An example of us implementing the agile methodology was the design prototype. While the final design for the AVC had not been finished, we developed a working model for the AVC so that we could continue development and start software testing. Now when the design is finished we will have already made significant progress on the software. 

More information on agile can be found at: [Agile Explanation](https://www.youtube.com/watch?v=MJR-EgHTA4E)
