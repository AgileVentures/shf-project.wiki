
We use PivotalTracker.  [SHF PivotalTracker](https://www.pivotaltracker.com/n/projects/1904891)


## Here's our workflow:

_(It looks complicated, but it's not. The diagram tries to show all possibilities. )_

![PivotalTracker workflow v 1.0](https://raw.githubusercontent.com/AgileVentures/shf-project/develop/docs/dev-workflow/pivotal_tracker_feature.png)


'entry' = what you do when you enter the state.  Ex: When you go to the **Waiting for Client** state, you first _press the Deliver button_

'exit' = the last thing you do so you can leave the state.  Ex:  The last thing you should do in the **Started** state is to make sure _all_rake_tasks_pass_


### Labels in PivotalTracker

- We assign a label for the current sprint in the form `sprint XX`  Ex:  _sprint 24_
- If a task in the **Backlog** or **Icebox** (a.k.a "backlog") has been addressed/finished/accomplished by some other task (it's been done because of overlap or duplication), then:
    -  we'll label it with the current or upcoming sprint so that we see it in the list of items we need to talk about in our team meetings (PivotalTracker will put it into the list of items for the sprint, which is what we go through and review in our team meetings), 
   
        _and_

    - we'll label it `needed?` to denote that the task may have already been addressed.  

   Ex:  the labels for the item (task) in PivotalTracker will be `sprint 24` and `needed?` 


---

_How was that diagram made?  This is all represented by a state machine in ruby code.  It's a [PivotalTrackerFeature class](https://github.com/AgileVentures/shf-project/blob/develop/docs/dev-workflow/pivotal_tracker_feature.rb) that `includes AASM` (the [Acts As a State Machine gem](https://github.com/aasm/aasm))._
_The diagram is generated with the `aasm_statecharts` gem, which reads that class and then uses `ruby-graphviz` to actually generate the `.png` file._
