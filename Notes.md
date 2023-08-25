# Thread Safety and Concurrency in JUCE

JUCE's GUI components are not thread-safe. That's why all component manipulations, repaints, and repositions should occur on the main message thread (also called the UI thread). If changes are done from another thread, like when using the observer pattern where the Audio Thread initiates the manipulations errors will occure.

There are at least the following treads at work:
  -  The Audio Thread: Processes audio data in real-time.
  -  The Message (UI) Thread: Handles user interactions and updates to the graphical interface.

## AsyncUpdater

These two threads need to operate independently to ensure real-time requirements of audio processing are met.
So, communication between these needs to be done indirectly e.g. using `AsyncUpdater`. The class provides a mechanism to request an update from any thread, and ensures that the handling of the update (the method handleAsyncUpdate()) is executed on the main message (UI) thread.

The function `triggerAsyncUpdate()` should be called from the Audio Thread and will make JUCE invoke `handleAsyncUpdate()` that will be on the UI Thread. The latter will handle the updates by using its one directional association to the processor class. If an update is triggered oftentimes before the handle function is sheduled, the handle function will only be executed once. This ensures efficiency, because it coalesces multiple update requests into a single callback. `cancelPendingUpdate()` needs to be called at least in destructors.

# Real-Time Safe Programming
In the Audio Thread we don't want to
- Allocate Memory (do it ahead of time)
- Wait for other threads (lockung or unlocking mutex)
- Wait for external hardware