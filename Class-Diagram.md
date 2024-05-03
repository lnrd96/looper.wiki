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

# The roles of the classes

1. LooperProcessor

    Purpose: Serves as the core audio processing unit within our plugin. It manages the application's state and notifies other components about state changes.
    Functions:
        Maintains the application state.
        Manages listeners for state changes through juce::ListenerList.
        Notifies these listeners whenever the state changes via the notifyStateChange() method.

2. AudioMemory

    Purpose: Handles the storage and retrieval of audio data necessary for looping functionality.
    Connection: Directly interacts with LooperProcessor for data required during audio processing.

3. StateChangeListener (Interface)

    Purpose: Provides a contract for components that need to respond to changes in the application state managed by LooperProcessor.
    Functionality: Components that implement this interface can react to state changes via the stateChanged(ApplicationState newState) method.

4. juce::AsyncUpdater

    Purpose: Facilitates safe and efficient communication between threads, particularly useful for updating the UI in response to non-UI thread operations.
    Functions:
        Allows components to request asynchronous updates using triggerAsyncUpdate().
        Handles the actual update in handleAsyncUpdate(), which is called on the main thread.

5. jucePluginEditor

    Purpose: Manages the graphical user interface for the plugin. It's responsible for presenting interactive elements and responding to user actions.
    Interaction: Uses juce::AsyncUpdater to safely update UI elements in response to state changes signaled from the LooperProcessor.

6. jucePluginProcessor

    Purpose: Acts as the bridge between the host application and the plugin's audio processing and user interface components.
    Responsibilities:
        Handles audio processing callbacks.
        Creates and manages the life cycle of jucePluginEditor.
        Translates between the plugin's internal processing and the host's requirements.