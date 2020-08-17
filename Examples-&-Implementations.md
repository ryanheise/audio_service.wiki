# User contributed examples

### Audio_Service_Example
[fl-audio](https://github.com/mohammadne/Flutter-Packages/tree/master/fl_audio) is a strong implementation of audio_service.
it focus on seperate audio code from your ui code very neatly and give you some points that how you could retrieve with audio Isolate to save your audio items and so on. 

Thanks to community and @ryanheise

### just_audio_service
[just_audio_service](https://github.com/yringler/just_audio_service) is a plugin implementation of audio_service using just_audio, which also supports persisting position in media. Currently in beta. PRs are welcome! The project contains an example.

It utilizes the [state pattern](https://refactoring.guru/design-patterns/state), and is implemented with separate classes for each state of none, connecting, playing, seeking, and stopped. This greatly simplifies state management and background audio service implementation, and improves maintainability.