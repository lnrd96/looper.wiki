JUCE's GUI components are not thread-safe. That's why all component manipulations, repaints, and repositions should occur on the main message thread (also called the UI thread). If changes are done from another thread, like when using the observer pattern where the au

There are at least the following treads at work:
  -  The Audio Thread: Processes audio data in real-time.
  -  The Message (UI) Thread: Handles user interactions and updates to the graphical interface.

These two threads need to operate independently to ensure real-time requirements of audio processing are met.
So, communication between these needs to be done indirectly e.g. using `AsyncUpdater`.