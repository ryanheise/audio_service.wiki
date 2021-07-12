# Frequently Asked Questions

Note: Some questions may be specific to version 0.17 or 0.18. These will be labelled as such.

## I think I found a bug! How can I report it?

First, it is a good idea to search through past GitHub issues to ensure that you are not posting a duplicate issue.

Second, it is a good idea to search through this FAQ, since some errors are not necessarily bugs, and can be avoided.

Finally, click on the [Issues](https://github.com/ryanheise/audio_service/issues) page and click the button to create a new bug report. Follow the instructions carefully and supply all requested information, leaving the section headings intact, but filling in the body of each section. Please do not delete or skip these sections as they are necessary in order to investigate a bug.

## (0.17) Why does nothing happen when calling `AudioService.start()`?

Make sure you have done the following:

1. Your background task entrypoint must be a top-level function, i.e. not inside a class.
2. If on Android, you must follow the Android setup instructions in the README file.
3. The notification on Android won't appear until the first time you call `AudioServiceBackground.setState(playing: true, ...)`.

## (0.17) Why do I get exceptions when I try to call any method on `AudioService`?

You must be connected before you can call `AudioService.start` and your background audio task must be started before you can send any messages to it (e.g. `play`, `skipToNext`, `customAction`, etc.).

`AudioService.start` is an asynchronous method and it takes time to start. The background audio task is not started until this method has completed. If you intend to send messages to the background audio task immediately after starting, you will therefore need to await the call to `start`. e.g.:

```dart
await AudioService.start(...);
await AudioService.updateQueue(...);
```

## Why aren't my notification buttons and headset buttons working?

On Android, such button clicks are handled by a broadcast receiver which must be declared in your `AndroidManifest.xml` file:

```xml
    <receiver android:name="com.ryanheise.audioservice.MediaButtonReceiver" >
      <intent-filter>
        <action android:name="android.intent.action.MEDIA_BUTTON" />
      </intent-filter>
    </receiver> 
```

If you configured your project prior to version 0.10.0, your old broadcast receiver configuration will no longer work and must be updated to the one above.

## (0.17) Why does my app get a `MissingPluginException`?

There are a number of possible reasons for this error:

1. You have not yet updated your project to the [Flutter 1.12 project structure](https://github.com/flutter/flutter/wiki/Upgrading-pre-1.12-Android-projects).
2. You have just recently added a new plugin to your app. You may need to shut down the VM and clear the cache.
3. Another plugin in your app is preventing normal plugin registration (unfortunately, one misbehaving plugin causes all other plugins in the app to generate the same error, so tracking down which one is causing it is a process of elimination.)

In the case of Android, (3) is usually caused by a plugin in your project that is still using the old v1 architecture and needs to be upgraded to the v2 architecture.

### Tracking down the culprit plugin

The simplest way to track down the culprit is as follows:

1. Fork or clone this repository along with its example.
2. Edit the example's `pubspec.yaml` and add all of your own app's dependencies to it. This should be enough to expose the same error when you run the example.
3. Now, narrow down the culprit plugin by using the binary search method by hand: Comment out half of your dependencies, and if the example still works, you know the culprit was in the half that you commented out. If it still crashes, then you know it's in the half that you didn't comment out. Either way, you've ruled out half. Next, just take the half of the dependencies that you've narrowed it down to deleting the others, and repeat the binary search process by cutting it in half.

When you find the culprit, you will probably find that it is a plugin that hasn't been updated in a while and therefore doesn't work with the latest plugin architecture. In that case, you can either replace the plugin by an alternative, submit a bug to the project in question, or upgrade the plugin yourself and submit a pull request to that project.

For more information about this error message, view the open Flutter issue [The Dreaded MissingPluginException](https://github.com/flutter/flutter/issues/62006).

Update: If you encounter this error on Android, another approach besides upgrading your plugins to the latest v2 architecture is to patch the flutter tool according to [this comment](https://github.com/flutter/flutter/issues/62006#issuecomment-772819253). Although note that this might complicate things when you use `flutter upgrade`, so you may prefer to get the culprit plugin fixed or replaced instead.
(Note:  Certain plugins (eg await Firebase.initializeApp();) CAN be called BEFORE runApp()  ... at top of:
void main() async {}

**others (await SharedPreferences.getInstance(); ) MUST be called from a Widget INSIDE of runApp()**

This was confusing to me and has not been clearly stated in any docs I've been able to find.

I suspect a lot of the people seeing "shared_preferences -- No implementation found for method getAll" were making the same mistake as I was ... trying to bind SharedPreferences too early in the load sequence.)  fyi in case it helps ...

Making a call to:
`WidgetsFlutterBinding.ensureInitialized()`

Should allow you to use `shared_preferences` prior to the `runApp` call as well.

## Why does the control center not appear on iOS?

This can result from a conflict with the `flutter_tts` plugin, which is also used in the example. (See the open issue [#202](https://github.com/ryanheise/audio_service/issues/202))

It can also result from your AVAudioSession settings. Use the [audio_session](https://pub.dev/packages/audio_session) package to configure appropriate AVAudioSession settings for your app. E.g.:

```dart
audioSession.configure(AudioSessionConfiguration.speech());
// or...
audioSession.configure(AudioSessionConfiguration.music());
// or a custom configuration:
audioSession.configure(...);
```

(Note: The default preset `AudioSessionConfiguration.music()` in audio_session 0.0.4 and earlier had some options set in it that were not appropriate for showing a notification. This is fixed in version 0.0.5 and later.)

## (0.17) Can I connect to AudioService from the background?

Certain Plugins like android_alarm_manager let your app "wake up" from the background and execute Dart code.

As of `audio_service` 0.9.0, you can connect to `AudioService` from such background Dart code, and then send messages to your already running background audio task. e.g.:

```dart
await AudioService.connect(); // Note: the "await" is necessary!
AudioService.play();
```

It is currently not possible to start a new background audio task from the background on Android, only to communicate with one that is already running. That is, you must still start the background audio task from the main isolate of your Flutter view.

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

## Can I pause audio when receiving an incoming call?

Yes. Some audio players may provide an option to do this for you. If not, you can use the [audio_session](https://pub.dev/packages/audio_session) library to listen to audio interruption events and play/pause as appropriate:

```dart
session.interruptionEventStream.listen((event) {
  // play/pause/duck audio depending on the event
});
```

See the [audio_session](https://pub.dev/packages/audio_session) package for further information.

## Is it possible to make the headphone (media) buttons work in a text-to-speech app?

There is an issue on Android, but there is a workaround. Android requires an active media session to route media button events to, and actual audio needs to be played to activate a media session (text-to-speech does not qualify). One trick is to play a short segment of silent audio to activate the session. You can use (0.17) `AudioServiceBackground.androidForceEnableMediaButtons()` or (0.18) `AudioService.androidForceEnableMediaButtons()` to achieve this.

## (0.17) How do I send arbitrary initialisation messages to the background task when starting it?

Arbitrary parameters can be passed to `AudioService.start` via the `params` parameter. You can use `AudioService.customAction(...)` to pass an arbitrary message to the background task after it has started. To ensure it has started, you must await the result of `AudioService.start`:

```dart
if (await AudioService.start(...)) {
  AudioService.customAction(...);
}
```

## (0.17) How do I communicate between the UI and background isolates

As per the README file:

> Keep in mind that your Flutter UI and background task run in separate isolates and do not share memory. The only way they communicate is via message passing. Your Flutter UI will only use the AudioService API to communicate with the background task, while your background task will only use the AudioServiceBackground API to interact with the clients, which include the Flutter UI.

There are a number of predefined messages you can pass from the UI to the background isolate via the `AudioService` API such as `play`, `pause`, `seekTo`, `skipToNext`, etc. If you want to send another message that is not one of the predefined messages in this API, you can use `customAction` (See "How do I send a custom action?").

There are also a number of predefined messages you can pass from the background to the UI isolate via the `AudioServiceBackground` API such as `setState`, `setMediaItem` and `setQueue`. If you want to send another message that is not one of the predefined messages in this API, you can use `sendCustomEvent` (See "How do I send a custom event?").

## How do I send a custom action?

If you want to send a message from the UI to your background audio task (0.17) or audio handler (0.18) but it is not one of the predefined messages defined in `AudioService`, you can send the message as a custom action. E.g.

```dart
// In your UI
await AudioService.customAction('setVolume', 0.5); // 0.17
await _audioHandler.customAction('setVolume', { 'value': 0.5 }); // 0.18
```

And then in your background audio task or audio handler, implement the corresponding callback:

```dart
// 0.17:
@override
Future<dynamic> onCustomAction(String name, dynamic arguments) async {
    if (name == 'setVolume') {
        _audioPlayer.setVolume(arguments);
    }
}
// 0.18:
@override
Future<dynamic> customAction(String name, [Map<String, dynamic>? extras]) async {
    if (name == 'setVolume') {
        _audioPlayer.setVolume(extras['value']);
    }
}
```

Note that the `arguments` parameter and the map values of the `extras` parameter must be any data structure that can be encoded by the [standard message codec](https://api.flutter.dev/flutter/services/StandardMessageCodec-class.html). If you return a value from this callback, it will also be returned back to the caller of `customAction`.

## How do I send a custom event?

If you want to send an event from your background audio task to the Flutter UI but it is not one of the predefined messages, you can send the message as a custom event. E.g.

```dart
// (0.17) In your background task
AudioServiceBackground.sendCustomEvent("itHappened");
// (0.18) In your audio handler
customEvent.add("itHappened");
```

And then in your Flutter UI:

```dart
// (0.17)
AudioService.customEventStream.listen((event) {
  print("Received event: $event");
}
// (0.18)
_audioHandler.customEvent.listen((event) {
  print("Received event: $event");
}
```

The event parameter can contain any data permitted by Dart's SendPort/ReceivePort API. Please consult the relevant documentation for further information. This means that you can create your own application-specific event class encapsulating event data relevant to your app.

## How do I update an existing `MediaItem`?

You cannot update fields in a `MediaItem` object since it is immutable, although in the same style as `ThemeData.copyWith`, you can use `MediaItem.copyWith` to create a copy with some fields modified. e.g.

```dart
modifiedMediaItem = mediaItem.copyWith(duration: duration);
```

If you are updating the current media item in your background audio task or audio handler, remember to broadcast this change to all clients:

```dart
AudioServiceBackground.setMediaItem(modifiedMediaItem); // 0.17
mediaItem.add(modifiedMediaItem); // 0.18
```

If you are updating a media item in the queue in your background audio task or audio handler, remember to broadcast your modified queue to all clients:

```dart
myQueue[pos] = modifiedMediaItem;
AudioServiceBackground.setQueue(myQueue); // 0.17
quuue.add(myQueue); // 0.18
```

## How can I stop the background task when the user swipes away the app in the task manager?

For Android, you can override the `onTaskRemoved` callback to control what happens when the user swipes away the task in the task manager. By default, the operating system will just clear your app's activity (UI) from memory leaving your service to run in the background with the audio. But you can override this callback to cause your service to also stop. In your background audio task or audio handler add:

```dart
  Future<void> onTaskRemoved() async {
    await onStop(); // 0.17
    await stop(); // 0.18
  }
```

If you use the `androidStopForegroundOnPause` option, when your audio is paused, the operating system moves your service to a lower priority level where it can be destroyed at any time to reclaim memory. If the user swipes away your task under these conditions, the operating system will destroy your service, and you may override this method to do any cleanup. For example:

```dart
  Future<void> onTaskRemoved() async {
    // 0.17
    if (!AudioServiceBackground.state.playing) {
      await onStop();
    }
    // 0.18
    if (!playbackState.value.playing) {
      await stop();
    }
  }
```

## Why is the Android seek bar black on some devices?

On some Android devices, the seek bar will only render correctly if the `androidNotificationIcon` option points to a monochrome white icon on a transparent background, and the `notificationColor` is set to a non-transparent color.

## How do I test the latest code on git?

Sometimes you may want to try out the latest code on git master, e.g. to try out a bug fix or new feature that hasn't been released yet. To do so, you can temporarily change your `pubspec.yaml` file to:

```yml
dependencies:
  audio_service:
    git: 
      url: https://github.com/ryanheise/audio_service.git
      ref: one-isolate
      path: audio_service
```

Note that the latest git code is not necessarily stable and should not be used in production.