## Queue

#### How to trace a call path through a queue
When we follow the subroutine call path to the point where the work is pushed into a queue, the clue usually is broken. next question is "Which one takes out from the queue & continue the work?" 

This is usually hard to follow if many wrappers are there to take out from the queue. we need back-trace each possible subroutine. and you know that the back-trace call path is much more difficult then forward traces(because there are too many possible callers and search space will explode very soon)

At this time, we need to focus on the task-queue pushing code, because worker threads usually cannot keep an eye on the queue directly, instead it is usually pending/suspending on some conditional variable, so after queue-pushing, some conditional variable will be signaled. we can back trace the call path by searching which routine will be waken up by the conditional variable.

#### How to make such kind of code easier to read
We can enqueue the task(function) together with the data to be processed, just like what's done here ［https://github.com/progschj/ThreadPool］

## Helper Member Function 
Too many helper function also create difficulty for reader, if what's done inside the function is not general enough, we should consider call a well-known lib function or just leave it as multiple line sources.
