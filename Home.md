### Purpose
This project is to demo customized activity shared element transition.
[[https://github.com/xhan-ri/activity-transition/blob/master/app/src/assets/activity_shared_element_transition.gif|demo gif]]

### How to use the app
Tap the the FAB button to launch the activity with shared element transition, tap again to go back to start activity.
### Problem:
- There is a jump of the image makes the transition not smooth
- Not sure why the start activity always have the exit transition executed and end activity always have the enter transition executed, even when I press back button to back to the start activity. That makes me have to override the exit/enter transition to make it looks a reverse animation.

### Reference
[Android developer site: Defining Custom Animations](http://developer.android.com/training/material/animations.html)

[Good post that explaining what's happening under the hood](http://www.androiddesignpatterns.com/2015/01/activity-fragment-shared-element-transitions-in-depth-part3a.html)

[An alternate way to do inter-activity view animation (maybe this the way we do it)](https://www.youtube.com/watch?v=CPxkoe2MraA)