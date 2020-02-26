# Tutorial

This tutorial walks you through the steps to create a Flutter app that uses `audio_service` to play audio in the background.

## Prerequisites

You should already have followed the project setup instructions in the `audio_service` [README](https://github.com/ryanheise/audio_service/blob/master/README.md). It will also help if you are familiar with Dart isolates.

## Concepts

This plugin runs all of your audio code in a separate "background" isolate that will survive the destruction of the main isolate that runs your Flutter UI. This allows your audio code to continue playing even when the UI is gone, or even destroyed and reclaimed from memory. Throughout this document, the code that runs in the main isolate will be referred to as your _UI_, and the code that runs in the background isolate will be referred to as the _background audio task_.

Since isolates do not share memory, your UI and background audio task will communicate via message passing. A number of standard messages that are defined for communicating from the UI to the background audio task, and these are defined as static methods in the `AudioService` class. They include:

* `start`
* `play`
* `pause`
* `skipToNext`
* `skipToPrevious`
* `stop`

The `start` method is special in that it also creates the background isolate.

Messages are received and handled by your background audio task by defining a subclass of `BackgroundAudioTask` and overriding corresponding callback methods:

* `onStart`
* `onPlay`
* `onPause`
* `onSkipToNext`
* `onSkipToPrevious`
* `onStop`

You need only override the particular callbacks that are useful in your app. There are additional standard messages, but if you need to send a message that is not among the predefined standard messages, you can use `customAction/onCustomAction`. None of these callbacks do anything by default, and it is entirely up to your app what code you want to execute in `onPlay`, `onPause`, `onSkipToNext`, and so on. This is where you actually write your code to play audio, or pause audio, or skip between different items.

Conversely, there are also a number of standard messages for communicating from the background audio task to the UI, and these are defined as static methods in the `AudioServiceBackground` class. They include:

* `setState`
* `setQueue`
* `setMediaItem`

Your background audio task should call `setState` to send a message to the UI whenever it changes audio playback states. The defined playback states are `playing`, `paused`, `buffering`, `skippingToNext` and others defined in the `BasicPlaybackState` enum. When your UI receives this message, it should update the UI to reflect the new state. Your background audio task should call `setQueue` to send a message to the UI whenever the queue (aka "playlist") changes, so that the UI can update its display (if you have one), and you should call `setMediaItem` to send a message to the UI whenever the currently playing item changes so that the UI can display this updated information. None of these messages are absolutely required, you will use only the particular messages that you need to communicate state changes that are useful to your app.

Your UI receives these messages not via callbacks but instead by listening to the following streams:

* `AudioService.playbackStateStream`
* `AudioService.queueStream`
* `AudioService.currentMediaItemStream`

This plugin defines a standard set of messages for the following reason: this set of messages can also be understood by other user interfaces besides your Flutter UI, including: smart watches, Android Auto, headphones with play/pause/skip buttons, lock screen, Android media notifications, and the iOS control center. Thus, when your background audio task sends the `setState` message to indicate a transition from `playing` to `paused`, this message will be received not only your Flutter UI, but also your lock screen, your car's Android Auto, and so on. Conversely, if you press the play button on one of these other UIs (e.g. on your watch), this message will be delivered to your background audio task allowing you to process play/pause requests from any connected UI.

Your Flutter UI can only send and receive messages to and from the background audio task while it is connected. Typically, your Flutter UI should only remain connected while it is visible, and while not connected, it will stop receiving messages. When your Flutter UI becomes visible, you should call `AudioService.connect`, and when your Flutter UI is gone, you should call `AudioService.disconnect`.

## First example

IN PROGRESS