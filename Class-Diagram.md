This class diagram omits the audio processing methods and attributes in order to focus on the relationship of the components regarding responsibilities and thread defering.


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