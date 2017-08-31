_**This is a Work In Progress! **_

NOTE:  This needs to be corrected: **We only press 'FINISH' during a team meeting** after everyone has had a chance to review and talk about the task. 


We use PivotalTracker.  [SHF PivotalTracker](https://www.pivotaltracker.com/n/projects/1904891)


Here's the basic workflow for a **FEATURE** (draft 1.0):

![PivotalTracker workflow v 1.0](https://raw.githubusercontent.com/AgileVentures/shf-project/develop/docs/dev-workflow/pivotal_tracker_feature.png)


'entry' = what you do when you enter the state.  Ex: When you go to the **Waiting for Client** state, you first _press the Deliver button_

'exit' = the last thing you do so you can leave the state.  Ex:  The last thing you should do in the **Started** state is to make sure _all_rake_tasks_pass_


### Labels in PivotalTracker

- We assign a label for the current sprint in the form `sprint XX`  Ex:  _sprint 24_
- If a task in the icebox (a.k.a "backlog") that has been addressed/finished/accomplished by some other task (it's been done because of overlap or duplication), then:
    -  we'll put it in the current or upcoming sprint so that we see it in the list of items we need to talk about in our team meetings (PivotalTracker will put it into the list of items for the sprint, which is what we go through and review in our team meetings), 
   
        _and_

    - we'll give it a label denoting that the task may have already been addressed.  (the label for that is _to be determined_)

   Ex:  the labels for the item (task) in PivotalTracker will be `sprint 24` and `possibly already done` (or whatever label we decide to use)
