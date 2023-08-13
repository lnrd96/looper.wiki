```mermaid
classDiagram
    class AudioMemory{

    }
    class LooperProcessor{
        ApplicationState
    }
    class PluginEditor{

    }
    class PluginProcessor{
 
    }
    PluginProcessor --> LooperProcessor
    PluginEditor --> PluginProcessor
    LooperProcessor --> AudioMemory

```