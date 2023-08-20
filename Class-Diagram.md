This class diagram is supposed to give a high level overview of the project architecture.


```mermaid
classDiagram
    class AudioMemory{

    }
    class LooperProcessor{
        ApplicationState getApplicationState();
        void addStateChangeListener(StateChangeListener* listener);
        void removeStateChangeListener(StateChangeListener* listener);
        juce::ListenerList<StateChangeListener> listeners;
        void notifyStateChange();
        ApplicationState state;
    }
    note for LooperProcessor "Calls `stateChanged() ` on `notifyStateChange()` to invoke listeners."
    class jucePluginEditor{

    }
    note for jucePluginEditor "Calls `triggerAsyncUpdate()` on `stateChanged()` to ensure thread responsibilities."
    class jucePluginProcessor{
 
    }
    class StateChangeListener {
      <<interface>>
      stateChanged(ApplicationState newState)
    }
    class juceAsyncUpdater {
       void handleAsyncUpdate();
       void triggerAsyncUpdate();
    }

    jucePluginProcessor --> LooperProcessor
    jucePluginEditor --> jucePluginProcessor
    StateChangeListener <|-- jucePluginEditor
    juceAsyncUpdater <|-- jucePluginEditor
    LooperProcessor --> AudioMemory
    LooperProcessor --> StateChangeListener

```