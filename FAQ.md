# Frequently Asked Questions

## Why does my app get a `MissingPluginException`?

Make sure you have upgraded your project to the [Flutter 1.12 project structure](https://github.com/flutter/flutter/wiki/Upgrading-pre-1.12-Android-projects) first. If you still get the error, it may be an issue of the specific combination of other plugins you're using. Make sure that the other plugins you're using have also been updated to support Flutter 1.12 (known as the v2 plugin model).

## Can this plugin be used with `alarm_manager`?

I have not personally used it, but if you do try, please ensure your project has been updated to the [Flutter 1.12 project structure](https://github.com/flutter/flutter/wiki/Upgrading-pre-1.12-Android-projects) first. If you still receive a `MissingPluginException`, you can try adding this to your `MainActivity.java` (suggestion by @rohansohonee):

```dart
public void configureFlutterEngine(@NonNull FlutterEngine flutterEngine) {
   GeneratedPluginRegistrant.registerWith(flutterEngine);
}
```

## Can this plugin be used with `audioplayers`

`audioplayers` has both worked and not worked at different times in the past. If it currently does not work, you can contact the author of that plugin and make a feature request.

Relevant information: For an audio player plugin to work with `audio_service` there needs to be clearly delineated roles between the two plugins such that only `audio_service` controls the various APIs involved in:

1. Enabling background execution
2. Displaying notifications, lock screen controls, Control Center info, etc.
3. Configuring the audio session
4. Handling remote controls from headsets, smart watches, car stereos, etc.
5. Handling audio focus events (e.g. if another app takes over audio focus temporarily)

If the other plugin does any of these things, the two plugins will overlap in responsibility and things will probably not work. In other words, you will need an audio player plugin that just plays audio, and doesn't take on any of these other responsibilities listed above.

If at present `audioplayers` doesn't work for you, you can alternatively try my plugin [`just_audio`](https://pub.dev/packages/just_audio) which was designed with this delineation in mind.

## How can I send custom messages from the background task to the UI?

The plugin doesn't provide an API for this (yet). However, you can use the standard Dart Isolates API to send arbitrary messages between isolates. Typically, the UI will create a `ReceivePort` and then register its `SendPort` in the `IsolateNameServer` under a particular name:

```dart
_receivePort = ReceivePort();
_receivePort.listen((message) {
  // handle message in your UI here
});
IsolateNameServer.registerPortWithName(_receivePort.sendPort, PORT_NAME);
```

Then in your background task, you can find this `SendPort` registered in the isolate name server and send messages via it:

```dart
SendPort sendPort = IsolateNameServer.lookupPortByName(PORT_NAME);
sendPort?.send(message);
```

## Can I pause audio when receiving an incoming call?

On Android, yes. In your background task, you must override the relevant callbacks for your use case:

```dart
  /// Called on Android when your app gains the audio focus.
  void onAudioFocusGained() {}

  /// Called on Android when your app loses audio focus for an unknown
  /// duration.
  void onAudioFocusLost() {}

  /// Called on Android when your app loses audio focus temporarily and should
  /// pause audio output for that duration.
  void onAudioFocusLostTransient() {}

  /// Called on Android when your app loses audio focus temporarily and may
  /// lower the audio output volume for that duration.
  void onAudioFocusLostTransientCanDuck() {}
```

The behaviour of focus on Android is documented [here](https://developer.android.com/guide/topics/media-apps/audio-focus).