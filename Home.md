This project is to demo customized activity shared element transition.
[[https://github.com/xhan-ri/activity-transition/blob/master/app/src/assets/activity_shared_element_transition.gif|demo gif]]

Problem:
- There is a jump of the image makes the transition not smooth
- Not sure why the start activity always have the exit transition executed and end activity always have the enter transition executed, even when I press back button to back to the start activity. That makes me have to override the exit/enter transition to make it looks a reverse animation.
