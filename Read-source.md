## Queue

When we follow the subroutine call path to the point where the work is pushed into a queue, the clue usually is broken. next question is "Which one takes out from the queue & continue the work?" 

This is usually hard to follow if many wrappers are there to take out from the queue. we need back-trace each possible subroutine. and you know that the back-trace call path is much more difficult then forward traces(because there are too many possible callers and search space will explode very soon)

At this time, we need to focus on the task-queue pushing code, because worker threads usually cannot keep an eye on the queue directly, instead it is usually pending/suspending on some conditional variable, so after queue-pushing, some conditional variable will be signaled. we can back trace the call path by searching which routine will be waken up by the conditional variable.