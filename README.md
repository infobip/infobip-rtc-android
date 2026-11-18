### Introduction

Infobip RTC is an Android SDK which enables you to take advantage of Infobip platform since it gives you the ability to
enrich your Android applications with real-time communications in minimum time, allowing you to focus on your
application's user experience and business logic. We currently support WebRTC calls between two web or app users, phone
calls between a web or app user and a phone endpoint, Viber calls, WhatsApp calls, calls to the Infobip Conversations platform, as well
as Room calls - calls with multiple participants.

Here you will find an overview and a quick guide on how to connect to Infobip platform. There is also an in-depth
reference documentation available.

### First-time setup

In order to use Infobip RTC, you need to have Web and In-app Calls enabled on your account and that's it!
You are ready to make Web and In-app calls. To learn how to enable them
see [the documentation](https://www.infobip.com/docs/voice-and-video/webrtc#set-up-web-and-in-app-calls).

### Getting the SDK

To acquire our SDK via Gradle dependency from the Maven Central repository, simply add the following snippet to your
`build.gradle` file:

```groovy
dependencies {
    implementation('com.infobip:infobip-rtc:+@aar') {
        transitive = true
    }
}
```

### Authentication

Since Infobip RTC is an SDK, it means you develop your own application, and you only use Infobip RTC as a dependency.
Your application has its own users, which we will call subscribers throughout this guide. So, in order to use Infobip
RTC, you need to register your subscribers on our platform. The credentials your subscribers use to connect to your
application are irrelevant to Infobip. We only need the identity they will use to present themselves. When we have the
subscriber's identity, we can generate a token assigned to that specific subscriber. With that token, your subscribers
can connect to our platform (using Infobip RTC SDK).

To generate these tokens for your subscribers, you need to call our
[`/webrtc/1/token`](https://www.infobip.com/docs/api/channels/webrtc-calls/webrtc/generate-webrtc-token) HTTP API method
using proper parameters. There you authenticate yourself against Infobip platform, so we can relate the subscriber's
token to you. Typically, generating a token occurs after your subscribers are authenticated inside your application. You
will receive the token in a response that you will use to make and receive calls
via [`InfobipRTC`](https://github.com/infobip/infobip-rtc-android/wiki/InfobipRTC) client in your Android application.

### Permissions

The permissions included in the SDK's manifest with the `dangerous` protection level are as follows:

- [`RECORD_AUDIO`](https://developer.android.com/reference/android/Manifest.permission.html#RECORD_AUDIO)
- [`CAMERA`](https://developer.android.com/reference/android/Manifest.permission#CAMERA)
- [`BLUETOOTH_CONNECT`](https://developer.android.com/reference/android/Manifest.permission#BLUETOOTH_CONNECT)

These permissions need to be requested at runtime inside your application.

On Android 12 or higher,
the [`BLUETOOTH_CONNECT`](https://developer.android.com/reference/android/Manifest.permission#BLUETOOTH_CONNECT)
permission is required to use bluetooth audio devices. The permission must be granted before making a call. There is no
need to request this permission on Android 11 or lower.

To request these permissions, you can use the following code:

```java
public class MainActivity {
    private void requestPermissions() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            if (permissionNotGranted(BLUETOOTH_CONNECT) || permissionNotGranted(RECORD_AUDIO) || permissionNotGranted(CAMERA)) {
                ActivityCompat.requestPermissions(this, new String[]{
                        RECORD_AUDIO,
                        CAMERA,
                        BLUETOOTH_CONNECT
                }, 200);
            }
        } else {
            if (permissionNotGranted(RECORD_AUDIO) || permissionNotGranted(CAMERA)) {
                ActivityCompat.requestPermissions(this, new String[]{
                        RECORD_AUDIO,
                        CAMERA
                }, 200);
            }
        }
    }

    private boolean permissionNotGranted(String permission) {
        return ContextCompat.checkSelfPermission(this, permission) != PERMISSION_GRANTED;
    }
}
```

> If you would like a more detailed explanation about requesting runtime permissions in Android, you can visit the
> following link: [Requesting Permissions](https://developer.android.com/training/permissions/requesting).

Additionally, the SDK's manifest includes permissions with the `normal` protection level, which are as follows:

- [`ACCESS_NETWORK_STATE`](https://developer.android.com/reference/android/Manifest.permission.html#ACCESS_NETWORK_STATE)
- [`INTERNET`](https://developer.android.com/reference/android/Manifest.permission.html#INTERNET)
- [`MODIFY_AUDIO_SETTINGS`](https://developer.android.com/reference/android/Manifest.permission#MODIFY_AUDIO_SETTINGS)
- [`WAKE_LOCK`](https://developer.android.com/reference/android/Manifest.permission.html#WAKE_LOCK)
- [`BLUETOOTH`](https://developer.android.com/reference/android/Manifest.permission#BLUETOOTH)

These permissions are automatically granted to the SDK and do not require additional runtime checks or requests.

### Getting an InfobipRTC instance

To utilize all the functionalities of InfobipRTC client, you need to obtain an instance of InfobipRTC interface.
This is done via [`getInstance`](https://github.com/infobip/infobip-rtc-android/wiki/InfobipRTC#get-instance) method:

```java
InfobipRTC infobipRTC = InfobipRTC.getInstance();
```

### Making a WebRTC call

You can call another WebRTC endpoint if you know their identity.
This is done via [`callWebrtc`](https://github.com/infobip/infobip-rtc-android/wiki/InfobipRTC#call-webrtc) method:

```java
private void example() {
    String token = obtainToken();
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    CallWebrtcRequest callWebrtcRequest = new CallWebrtcRequest(
            token,
            getApplicationContext(),
            "Alice",
            new DefaultWebrtcCallEventListener()
    );
    WebrtcCallOptions webrtcCallOptions = WebrtcCallOptions.builder()
            .autoReconnect(true) // Required in order to receive ReconnectingEvent and ReconnectedEvent events
            .build();
    try {
        WebrtcCall call = infobipRTC.callWebrtc(callWebrtcRequest, webrtcCallOptions);
    } catch (MissingPermissionsException | IllegalStatusException e) {
        Log.e("InfobipRTC", String.format("Error calling WebRTC endpoint: %s", e.getMessage()));
    }
}
```

Or if you want to initiate video call:

```java
private void example() {
    String token = obtainToken();
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    CallWebrtcRequest callWebrtcRequest = new CallWebrtcRequest(
            token,
            getApplicationContext(),
            "Alice",
            new DefaultWebrtcCallEventListener()
    );
    WebrtcCallOptions webrtcCallOptions = WebrtcCallOptions.builder()
            .video(true)
            .autoReconnect(true) // Required in order to receive ReconnectingEvent and ReconnectedEvent events
            .build();
    try {
        WebrtcCall call = infobipRTC.callWebrtc(callWebrtcRequest, webrtcCallOptions);
    } catch (MissingPermissionsException | IllegalStatusException e) {
        Log.e("InfobipRTC", String.format("Error calling WebRTC endpoint: %s", e.getMessage()));
    }
}
```

As you can see, [`callWebrtc`](https://github.com/infobip/infobip-rtc-android/wiki/InfobipRTC#call-webrtc) method
returns an instance of [`WebrtcCall`](https://github.com/infobip/infobip-rtc-android/wiki/WebrtcCall) as a result.
With it, you can track the status of your call, respond to events, and invoke call actions.

In order to respond to certain actions during the call, you need to set up event handlers. You can forward said listener
through the last parameter `webrtCallEventListener` in the WebRTC call request when making a WebRTC call (as shown in
previous example), or you can set it up when call is created via
the [`setEventListener`](https://github.com/infobip/infobip-rtc-android/wiki/WebrtcCall#set-event-listener)
method as shown in the following example:

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();

    WebrtcCallEventListener webrtcCallEventListener = new WebrtcCallEventListener() {
        @Override
        public void onRinging(CallRingingEvent callRingingEvent) {
            Log.d("WebRTC", "Call ringing...");
        }

        @Override
        public void onEarlyMedia(CallEarlyMediaEvent callEarlyMediaEvent) {
            Log.d("WebRTC", "Ringback tone received!");
        }

        @Override
        public void onEstablished(CallEstablishedEvent callEstablishedEvent) {
            Log.d("WebRTC", "Call established!");
        }

        @Override
        public void onHangup(CallHangupEvent callHangupEvent) {
            Log.d("WebRTC", "Call hung up!");
        }

        @Override
        public void onError(ErrorEvent errorEvent) {
            Log.d("WebRTC", "Oops, something went wrong! Message: " + errorEvent.getErrorCode().toString());
        }

        @Override
        public void onCameraVideoAdded(CameraVideoAddedEvent cameraVideoAddedEvent) {
            Log.d("WebRTC", "Local camera video added!");
        }

        @Override
        public void onCameraVideoUpdated(CameraVideoUpdatedEvent cameraVideoUpdatedEvent) {
            Log.d("WebRTC", "Local camera video updated!");
        }

        @Override
        public void onCameraVideoRemoved() {
            Log.d("WebRTC", "Local camera video removed!");
        }

        @Override
        public void onScreenShareAdded(ScreenShareAddedEvent screenShareAddedEvent) {
            Log.d("WebRTC", "Local screen share added!");
        }

        @Override
        public void onScreenShareRemoved(ScreenShareRemovedEvent screenShareRemovedEvent) {
            Log.d("WebRTC", String.format("Local screen share removed! Reason: %s", screenShareRemovedEvent.getReason().toString()));
        }

        @Override
        public void onRemoteCameraVideoAdded(CameraVideoAddedEvent cameraVideoAddedEvent) {
            Log.d("WebRTC", "Remote camera video added!");
        }

        @Override
        public void onRemoteCameraVideoRemoved() {
            Log.d("WebRTC", "Remote camera video removed!");
        }

        @Override
        public void onRemoteScreenShareAdded(ScreenShareAddedEvent screenShareAddedEvent) {
            Log.d("WebRTC", "Remote screen share added!");
        }

        @Override
        public void onRemoteScreenShareRemoved() {
            Log.d("WebRTC", "Remote screen share removed!");
        }

        @Override
        public void onRemoteMuted() {
            Log.d("WebRTC", "Remote muted!");
        }

        @Override
        public void onRemoteUnmuted() {
            Log.d("WebRTC", "Remote unmuted!");
        }

        @Override
        public void onCallRecordingStarted(CallRecordingStartedEvent callRecordingStartedEvent) {
            Log.d("WebRTC", "Call recording started!");
        }

        @Override
        public void onReconnecting(ReconnectingEvent reconnectingEvent) {
            Log.d("WebRTC", "Call reconnecting...");
        }

        @Override
        public void onReconnected(ReconnectedEvent reconnectedEvent) {
            Log.d("WebRTC", "Call reconnected!");
        }

        @Override
        public void onRemoteDisconnected(RemoteDisconnectedEvent remoteDisconnectedEvent) {
            Log.d("WebRTC", "Remote disconnected!");
        }

        @Override
        public void onRemoteReconnected(RemoteReconnectedEvent remoteReconnectedEvent) {
            Log.d("WebRTC", "Remote reconnected!");
        }
    };

    webrtcCall.setEventListener(webrtcCallEventListener);
}
```

To get the current event listener, use
the [`getEventListener`](https://github.com/infobip/infobip-rtc-android/wiki/WebrtcCall#get-event-listener) method:

```java
WebrtcCallEventListener webrtcCallEventListener = webrtcCall.getEventListener();
```

When event handlers are set up and the call is established, there are a few things that you can do with the actual call.
You can find the full list of actions available in
the [`documentation`](https://github.com/infobip/infobip-rtc-android/wiki/WebrtcCall)

One of them, of course, is to hang up.
That can be done via the [`hangup`](https://github.com/infobip/infobip-rtc-android/wiki/WebrtcCall#hangup) method on the
call,
and after that, both endpoints receive a `hangup` event upon hang up completion.

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    webrtcCall.hangup();
}
```

You can simulate a digit press during the call, by sending DTMF codes (Dual-Tone Multi-Frequency).
This is achieved via [`sendDTMF`](https://github.com/infobip/infobip-rtc-android/wiki/Call#send-dtmf) method.
Valid DTMF codes are digits from `0`-`9`, `*` and `#`.

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    try {
        webrtcCall.sendDTMF("7");
    } catch (ActionFailedException e) {
        Log.w("WebRTC", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
    }
}
```

During the call, you can also mute (and unmute) your audio:

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    try {
        webrtcCall.mute(true);
    } catch (ActionFailedException e) {
        Log.w("WebRTC", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
    }
}
```

To check if audio is muted, call [`muted`](https://github.com/infobip/infobip-rtc-android/wiki/Call#muted) method in the
following manner:

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    boolean isAudioMuted = webrtcCall.muted();
}
```

Sound can also be played on the speakerphone during the call. That option can be toggled as many times as you like,
just call the [`speakerphone`](https://github.com/infobip/infobip-rtc-android/wiki/Call#set-speakerphone) method with
the appropriate parameter. By default, it is disabled, you can enable it as shown below:

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    webrtcCall.speakerphone(true);
}
```

To check if the speakerphone is enabled,
call the [`speakerphone`](https://github.com/infobip/infobip-rtc-android/wiki/Call#get-speakerphone) method as shown in
the example below:

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    boolean isSpeakerphoneEnabled = webrtcCall.speakerphone();
}
```

_To have better control over all connected audio devices, such as bluetooth or wired headsets, you can utilize
the [`AudioDeviceManager`](https://github.com/infobip/infobip-rtc-android/wiki/Call#audioDeviceManager) which allows you
to manage and monitor audio device changes during a call._

Also, you can check the [`call status`](https://github.com/infobip/infobip-rtc-android/wiki/CallStatus):

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    CallStatus status = webrtcCall.status();
}
```

Also, you can check call information, such
as [`duration`](https://github.com/infobip/infobip-rtc-android/wiki/Call#duration),
[`start time`](https://github.com/infobip/infobip-rtc-android/wiki/Call#start-time),
[`establish time`](https://github.com/infobip/infobip-rtc-android/wiki/Call#establish-time)
and [`end time`](https://github.com/infobip/infobip-rtc-android/wiki/Call#end-time) by calling these methods:

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    int duration = webrtcCall.duration();
    Date startTime = webrtcCall.startTime();
    Date establishTime = webrtcCall.establishTime();
    Date endTime = webrtcCall.endTime();
}
```

At any time during the WebRTC call, users can add or remove their camera videos.  
In order to handle the local video media, You should set up the `onCameraVideoAddedEvent`, `onCameraVideoUpdatedEvent`
and `onCameraVideoRemovedEvent` listeners.   
In order to handle remote video media, You should set up the `onRemoteCameraVideoAddedEvent`
and `onRemoteCameraVideoRemovedEvent` listeners.

For handling both the local video and the remote video media, you need to attach the video track received
in `cameraVideoAddedEvent` event to video UI element.

You can use `com.infobip.webrtc.sdk.api.video.VideoRenderer` class to display remote and local videos on the UI:

```xml

<com.infobip.webrtc.sdk.api.video.VideoRenderer
        android:id="@+id/remote_video"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>
```

Then, in your code, set up these renderers:

```java

@Override
protected void onCreate(Bundle savedInstanceState) {
    //...
    VideoRenderer localVideoRenderer = findViewById(R.id.local_video);
    localVideoRenderer.init();
    localVideoRenderer.setScalingType(RendererCommon.ScalingType.SCALE_ASPECT_FIT); // choose scaling type that best fits your needs

    VideoRenderer remoteVideoRenderer = findViewById(R.id.remote_video);
    remoteVideoRenderer.init();
    remoteVideoRenderer.setScalingType(RendererCommon.ScalingType.SCALE_ASPECT_FIT);
}
```

When the `cameraVideoAddedEvent` event is received, connect video tracks to their respective renderers:

```java

@Override
public void onCameraVideoAdded(CameraVideoAddedEvent cameraVideoAddedEvent) {
    VideoRenderer localVideoRenderer = findViewById(R.id.local_video);
    RTCVideoTrack localRTCVideoTrack = cameraVideoAddedEvent.getTrack();
    localRTCVideoTrack.addSink(localVideoRenderer);
}

@Override
public void onRemoteCameraVideoAdded(CameraVideoAddedEvent cameraVideoAddedEvent) {
    VideoRenderer remoteVideoRenderer = findViewById(R.id.remote_video);
    RTCVideoTrack remoteRTCVideoTrack = cameraVideoAddedEvent.getTrack();
    remoteRTCVideoTrack.addSink(remoteVideoRenderer);
}
```

You can turn on the camera using the
[`cameraVideo`](https://github.com/infobip/infobip-rtc-android/wiki/WebrtcCall#camera-video) method.

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
    try {
        webrtcCall.cameraVideo(true);
    } catch (ActionFailedException e) {
        Log.w("WebRTC", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
    }
}
```

Users can also start or stop sharing their screen.
You should handle following events for local screen share: `screenShareAddedEvent` and `screenShareRemovedEvent`, and
for the remote screen share, you should handle the following events: `participantScreenShareAddedEvent`
and `participantScreenShareRemovedEvent`.

Upon receiving `screenShareAddedEvent`, You need to connect the appropriate video track to the appropriate renderer,
just like handling camera video:

```java

@Override
public void onScreenShareAdded(ScreenShareAddedEvent screenShareAddedEvent) {
    VideoRenderer localScreenShareRenderer = findViewById(R.id.local_screen_share);
    RTCVideoTrack localRTCScreenShareTrack = screenShareAddedEvent.getTrack();
    localRTCScreenShareTrack.addSink(localScreenShareRenderer);
}

@Override
public void onRemoteScreenShareAdded(ScreenShareAddedEvent screenShareAddedEvent) {
    VideoRenderer remoteScreenShareRenderer = findViewById(R.id.remote_screen_share);
    RTCVideoTrack remoteRTCScreenShareTrack = screenShareAddedEvent.getTrack();
    remoteRTCScreenShareTrack.addSink(remoteScreenShareRenderer);
}
```

You can turn on the screen share using the
[`startScreenShare`](https://github.com/infobip/infobip-rtc-android/wiki/WebrtcCall#start-screen-share) method.

> Note: Starting from Android 14, screen share must be started from a foreground service. For more information, please
> refer to the [Screen Share](https://github.com/infobip/infobip-rtc-android/wiki/Screen-Share) tutorial.

```java
private void startScreenShare(int resultCode, Intent data) {
    try {
        ScreenCapturer screenCapturer = new ScreenCapturer(resultCode, data);
        InfobipRTC infobipRTC = InfobipRTC.getInstance();
        WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
        if (webrtcCall != null) {
            webrtcCall.startScreenShare(screenCapturer);
        }
    } catch (ActionFailedException e) {
        Log.e("ScreenShareService", "Failed to start screen share", e);
    }
}
```

To resize the capture whenever the shared content changes - whether due to rotation or a different windowing mode, use
the [`resetScreenShare`](https://github.com/infobip/infobip-rtc-android/wiki/WebrtcCall#reset-screen-share) method.

### Example

```java
public class MainActivity extends AppCompatActivity {
    @Override
    public void onConfigurationChanged(Configuration newConfig) {
        super.onConfigurationChanged(newConfig);

        // Check for screen size or orientation changes
        if ((newConfig.configChanges & (Configuration.CONFIG_SCREEN_SIZE | Configuration.CONFIG_ORIENTATION)) != 0) {
            InfobipRTC infobipRTC = InfobipRTC.getInstance();
            WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
            if (webrtcCall != null) {
                webrtcCall.resetScreenShare();
            }
        }
    }
}
```

And to turn the screen share off, You can use
[`stopScreenShare`](https://github.com/infobip/infobip-rtc-android/wiki/WebrtcCall#stop-screen-share) method.

```java
private void example() {
    try {
        InfobipRTC infobipRTC = InfobipRTC.getInstance();
        WebrtcCall webrtcCall = (WebrtcCall) infobipRTC.getActiveCall();
        webrtcCall.stopScreenShare();
    } catch (ActionFailedException e) {
        Log.w("WebRTC", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
    }
}
```

### Making a phone call

Making a phone call is similar to calling a regular WebRTC endpoint, you just use
the [`callPhone`](https://github.com/infobip/infobip-rtc-android/wiki/InfobipRTC#call-phone) method instead
of [`callWebrtc`](https://github.com/infobip/infobip-rtc-android/wiki/InfobipRTC#call-webrtc).
There is also a method overload which accepts a second
parameter, [`phoneCallOptions`](https://github.com/infobip/infobip-rtc-android/wiki/PhoneCallOptions), through which you
can define parameters such as `audio`, `audioOptions` and `from`, whose value will display the calling phone device as
the Caller ID. The result of
the [`callPhone`](https://github.com/infobip/infobip-rtc-android/wiki/InfobipRTC#call-phone) is an instance of
[`PhoneCall`](https://github.com/infobip/infobip-rtc-android/wiki/PhoneCall), with which you can do several actions,
such as muting the call, hanging it up, checking its start time, answer time, duration and more.

```java
private void example() {
    String token = obtainToken();
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    CallPhoneRequest callPhoneRequest = new CallPhoneRequest(
            token,
            getApplicationContext(),
            "41793026727",
            new DefaultPhoneCallEventListener()
    );
    PhoneCallOptions phoneCallOptions = PhoneCallOptions.builder().from("33712345678").build();
    try {
        PhoneCall call = infobipRTC.callPhone(callPhoneRequest, phoneCallOptions);
    } catch (MissingPermissionsException | IllegalStatusException e) {
        Log.e("InfobipRTC", String.format("Error calling phone endpoint: %s", e.getMessage()));
    }
}

```

### Making a Viber call

Using the [`callViber`](https://github.com/infobip/infobip-rtc-android/wiki/InfobipRTC#call-viber) method is similar to
previously described methods. In this case, call's destination is Viber application. Unlike the
[`callPhone`](https://github.com/infobip/infobip-rtc-android/wiki/InfobipRTC#call-phone) method, parameter `from` is
required and is passed as part of
the [`CallViberRequest`](https://github.com/infobip/infobip-rtc-android/wiki/CallViberRequest). Additionally, it has to
be a Viber Voice number. The result of
the [`callViber`](https://github.com/infobip/infobip-rtc-android/wiki/InfobipRTC#call-viber) is an instance of
[`ViberCall`](https://github.com/infobip/infobip-rtc-android/wiki/ViberCall) on which you can do several actions, such
as muting the call, hanging it up, checking its start time, answer time, duration and more.

```java
private void example() {
    String token = obtainToken();
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    CallViberRequest callViberRequest = new CallViberRequest(
            token,
            getApplicationContext(),
            "41793026727",
            "33712345678",
            new DefaultViberCallEventListener()
    );
    try {
        ViberCall call = infobipRTC.callViber(callViberRequest);
    } catch (MissingPermissionsException | IllegalStatusException e) {
        Log.e("InfobipRTC", String.format("Error calling Viber endpoint: %s", e.getMessage()));
    }
}
```

### Making a WhatsApp call

Using the [`callWhatsApp`](https://github.com/infobip/infobip-rtc-android/wiki/InfobipRTC#call-whatsapp) method is
similar to previously described methods. In this case, call's destination is WhatsApp application. Parameter `from` is
required and is passed as part of
the [`CallWhatsAppRequest`](https://github.com/infobip/infobip-rtc-android/wiki/CallWhatsAppRequest). The destination
is a [`WhatsAppDestination`](https://github.com/infobip/infobip-rtc-android/wiki/WhatsAppDestination) identified either
by a phone number or by a WhatsApp Business-Scoped User ID (BSUID). The result of
the [`callWhatsApp`](https://github.com/infobip/infobip-rtc-android/wiki/InfobipRTC#call-whatsapp) is an instance of
[`WhatsAppCall`](https://github.com/infobip/infobip-rtc-android/wiki/WhatsAppCall) on which you can do several actions,
such as muting the call, hanging it up, checking its start time, answer time, duration and more.

```java
private void example() {
    String token = obtainToken();
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    CallWhatsAppRequest callWhatsAppRequest = new CallWhatsAppRequest(
            token,
            getApplicationContext(),
            "41793026727",
            WhatsAppDestination.phoneNumber("33712345678"),
            new DefaultWhatsAppCallEventListener()
    );
    try {
        WhatsAppCall call = infobipRTC.callWhatsApp(callWhatsAppRequest);
    } catch (MissingPermissionsException | IllegalStatusException e) {
        Log.e("InfobipRTC", String.format("Error calling WhatsApp endpoint: %s", e.getMessage()));
    }
}
```

To call a user identified by a BSUID, use `WhatsAppDestination.bsuid("US.13491208655302741918")` instead.

### Receiving a WebRTC call

There are two ways to receive a WebRTC call, both of which require setting up a listener for incoming calls.

#### Receiving a call via push notification

> Note: To enable push notifications for your application, you must follow the setup process outlined in
> [the documentation](https://www.infobip.com/docs/voice-and-video/webrtc#declare-a-webrtc-application-getstartedwith-rtc-sdk).

The first method for receiving a call is by listening for push notifications. These notifications are sent from the
Infobip platform to the appropriate device, and you need to provide your FCM server key for this functionality.

To handle push notifications within your application, extend the
[`FirebaseMessagingService`](https://firebase.google.com/docs/reference/android/com/google/firebase/messaging/FirebaseMessagingService)
class and override the
[`onMessageReceived`](https://firebase.google.com/docs/reference/android/com/google/firebase/messaging/FirebaseMessagingService#onMessageReceived(com.google.firebase.messaging.RemoteMessage))
method. In this method, you can pass the push notification to the Infobip's SDK using the
[`handleIncomingCall`](https://github.com/infobip/infobip-rtc-android/wiki/InfobipRTC#handle-incoming-call) method. A
complete tutorial on integrating Firebase into your app can be
found [`here`](https://firebase.google.com/docs/android/setup).

This is the recommended approach, as it is more energy-efficient. The connection does not stay alive, reducing battery
usage, while the device only listens for incoming push notifications.

Below is an example of how to listen for push notifications:

```java
private void example() {
    String token = obtainToken();
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    infobipRTC.enablePushNotification(token, getApplicationContext(), "454d142b-a1ad-239a-d231-227fa335aadc3");
}
```

Once push notifications are set up, you can handle incoming calls in your application as demonstrated in the following
example:

```java
class FcmService extends FirebaseMessagingService {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();

    @Override
    public void onMessageReceived(RemoteMessage remoteMessage) {
        Map<String, String> payload = remoteMessage.getData();
        infobipRTC.handleIncomingCall(
                payload,
                getApplicationContext(),
                incomingWebrtcCallEvent -> {
                    IncomingWebrtcCall incomingWebrtcCall = incomingWebrtcCallEvent.getIncomingWebrtcCall();
                    incomingWebrtcCall.setEventListener(new DefaultWebrtcCallEventListener());
                    // Accept or decline the incoming WebRTC call
                    WebrtcCallOptions webrtcCallOptions = WebrtcCallOptions.builder()
                            .autoReconnect(true) // Required in order to receive ReconnectingEvent and ReconnectedEvent events
                            .build();
                    incomingWebrtcCall.accept(webrtcCallOptions);  // or incomingWebrtcCall.decline();
                }
        );
    }
}
```

When implementing Firebase Cloud Messaging (FCM) in your application, each app installation on a device is assigned a
unique device token. By calling the
[`enablePushNotification`](https://github.com/infobip/infobip-rtc-android/wiki/InfobipRTC#enable-push-notification)
method on a device, the token is sent to the Infobip WebRTC platform, where it is associated with the user’s identity
and the provided push configuration.

Since device tokens may change during the application's lifecycle, handling these changes is necessary. To facilitate
this, we provide an Android service
called [`FcmTokenRefresher`](https://github.com/infobip/infobip-rtc-android/wiki/FcmTokenRefresher),
which automatically manages token changes. To use this service, include the following in your
app's `AndroidManifest.xml` file:

```xml

<application>
    <service
            android:name="com.infobip.webrtc.sdk.impl.push.FcmTokenRefresher"
            android:exported="false"/>
</application>
```

However, if you have your own service that extends the
[`FirebaseMessagingService`](https://firebase.google.com/docs/reference/android/com/google/firebase/messaging/FirebaseMessagingService),
and it is already registered in the manifest, the Infobip service will not be used for handling device token changes, as
Infobip’s SDK also extends this service.

To solve this issue implement the following code in your Firebase messaging service:

```java
class FcmService extends FirebaseMessagingService {

    @Override
    public void onMessageReceived(RemoteMessage remoteMessage) {
        // remains unchanged
    }

    @Override
    public void onNewToken(String token) {
        // Forward the Firebase token to Infobip's SDK
        PushRegistrationService.updatePushRegistration(getApplicationContext(), token);
        // Handle Firebase token as needed
        // TODO: your code here
    }
}
```

By using the [`PushRegistrationService`](https://github.com/infobip/infobip-rtc-android/wiki/PushRegistrationService),
token updates will be managed correctly while ensuring seamless integration with Infobip’s WebRTC platform.

#### Receiving a call via active connection

The second way to receive a call is to connect once via WebSocket connection to our Infobip WebRTC platform, keep the
connection active,
and receive calls via that connection. All this is implemented in our SDK, you just need to call the
[`registerForActiveConnection`](https://github.com/infobip/infobip-rtc-android/wiki/InfobipRTC#register-for-active-connection)
method to actually start listening for incoming calls. The third parameter is the listener that is fired upon an
incoming call.

The downside of this approach is that your app will consume a significant amount of battery, because it persists the
connection. We recommend the first approach.

```java
private void example() {
    String token = obtainToken();
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    infobipRTC.registerForActiveConnection(
            token,
            getApplicationContext(),
            (IncomingCallEventListener) incomingWebrtcCallEvent -> {
                IncomingWebrtcCall incomingWebrtcCall = incomingWebrtcCallEvent.getIncomingWebrtcCall();
                incomingWebrtcCall.setEventListener(new DefaultWebrtcCallEventListener());
                // Accept or decline the incoming WebRTC call
                WebrtcCallOptions webrtcCallOptions = WebrtcCallOptions.builder()
                        .autoReconnect(true) // Required in order to receive ReconnectingEvent and ReconnectedEvent events
                        .build();
                incomingWebrtcCall.accept(webrtcCallOptions);  // or incomingWebrtcCall.decline();
            }
    );
}
```

### Joining a room call

You can join a room call with other WebRTC endpoints. The room call will start as soon as at least one participant
joins. There can be up to 15 participants in a room simultaneously.

Joining the Room is done via the [`joinRoom`](https://github.com/infobip/infobip-rtc-android/wiki/InfobipRTC#join-room)
method:

```java
private void example() {
    String token = obtainToken();
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    RoomRequest roomRequest = new RoomRequest(
            token,
            getApplicationContext(),
            new DefaultRoomCallEventListener(),
            "room-demo"
    );
    RoomCallOptions roomCallOptions = RoomCallOptions.builder()
            .autoReconnect(true) // Required in order to receive ReconnectingEvent and ReconnectedEvent events
            .build();
    try {
        RoomCall roomCall = infobipRTC.joinRoom(roomRequest, roomCallOptions);
    } catch (MissingPermissionsException | IllegalStatusException e) {
        Log.e("InfobipRTC", String.format("Error joining room call: %s", e.getMessage()));
    }
}
```

Also, You can join the room with video:

```java
    private void example() {
    String token = obtainToken();
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    RoomRequest roomRequest = new RoomRequest(
            token,
            getApplicationContext(),
            new DefaultRoomCallEventListener(),
            "room-demo"
    );
    RoomCallOptions roomCallOptions = RoomCallOptions.builder()
            .video(true)
            .autoReconnect(true) // Required in order to receive ReconnectingEvent and ReconnectedEvent events
            .build();
    try {
        RoomCall roomCall = infobipRTC.joinRoom(roomRequest, roomCallOptions);
    } catch (MissingPermissionsException | IllegalStatusException e) {
        Log.e("InfobipRTC", String.format("Error joining room call: %s", e.getMessage()));
    }
}
```

After the participant successfully joined the room,
the [`RoomJoinedEvent`](https://github.com/infobip/infobip-rtc-android/wiki/RoomJoinedEvent) event, with a list of
`participants` that are already in that room, will be emitted, so that you can show those participants on the screen.
Also, the rest of the participants will
receive [`ParticipantJoinedEvent`](https://github.com/infobip/infobip-rtc-android/wiki/ParticipantJoinedEvent) event,
with information about the participant that just joined the room, so that you can show that participant's information on
other screens.

As you can see, the [`joinRoom`](https://github.com/infobip/infobip-rtc-android/wiki/InfobipRTC#join-room) method
returns an instance of [`RoomCall`](https://github.com/infobip/infobip-rtc-android/wiki/RoomCall) as the result. With
it, you can track the status of your room call and do some actions (mute, leave, speakerphone...) in the room.

In order to respond to certain actions during the room call, you need to set up event handlers.
You can forward said listener through the parameter `roomCallEventListener` in the room request when joining a room (as
shown in previous example), or you can set it up when the room call is created via
the [`setEventListener`](https://github.com/infobip/infobip-rtc-android/wiki/RoomCall#set-event-listener)
method as shown in the following example:

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    RoomCall roomCall = infobipRTC.getActiveRoomCall();

    RoomCallEventListener roomCallEventListener = new RoomCallEventListener() {
        @Override
        public void onRoomJoined(RoomJoinedEvent roomJoinedEvent) {
            Log.d("Room", "Room joined!");
        }

        @Override
        public void onRoomLeft(RoomLeftEvent roomLeftEvent) {
            Log.d("Room", "Room left!");
        }

        @Override
        public void onError(ErrorEvent errorEvent) {
            Log.d("Room", String.format("Oops, something went wrong! Message: %s", errorEvent.getErrorCode().toString()));
        }

        @Override
        public void onCameraVideoAdded(CameraVideoAddedEvent cameraVideoAddedEvent) {
            Log.d("Room", "Local camera video added!");
        }

        @Override
        public void onCameraVideoUpdated(CameraVideoUpdatedEvent cameraVideoUpdatedEvent) {
            Log.d("Room", "Local camera video updated!");
        }

        @Override
        public void onCameraVideoRemoved() {
            Log.d("Room", "Local camera video removed!");
        }

        @Override
        public void onScreenShareAdded(ScreenShareAddedEvent screenShareAddedEvent) {
            Log.d("Room", "Local screen share added!");
        }

        @Override
        public void onScreenShareRemoved(ScreenShareRemovedEvent screenShareRemovedEvent) {
            Log.d("Room", String.format("Local screen share removed! Reason: %s", screenShareRemovedEvent.getReason().toString()));
        }

        @Override
        public void onParticipantJoining(ParticipantJoiningEvent participantJoiningEvent) {
            Log.d("Room", String.format("Participant %s joining!", participantJoiningEvent.getParticipant().getEndpoint().identifier()));
        }

        @Override
        public void onParticipantJoined(ParticipantJoinedEvent participantJoinedEvent) {
            Log.d("Room", String.format("Participant %s joined!", participantJoinedEvent.getParticipant().getEndpoint().identifier()));
        }

        @Override
        public void onParticipantLeft(ParticipantLeftEvent participantLeftEvent) {
            Log.d("Room", String.format("Participant %s left!", participantLeftEvent.getParticipant().getEndpoint().identifier()));
        }

        @Override
        public void onParticipantCameraVideoAdded(ParticipantCameraVideoAddedEvent participantCameraVideoAddedEvent) {
            Log.d("Room", String.format("Participant %s added camera video!", participantCameraVideoAddedEvent.getParticipant().getEndpoint().identifier()));
        }

        @Override
        public void onParticipantCameraVideoRemoved(ParticipantCameraVideoRemovedEvent participantCameraVideoRemovedEvent) {
            Log.d("Room", String.format("Participant %s removed camera video!", participantCameraVideoRemovedEvent.getParticipant().getEndpoint().identifier()));
        }

        @Override
        public void onParticipantScreenShareAdded(ParticipantScreenShareAddedEvent participantScreenShareAddedEvent) {
            Log.d("Room", String.format("Participant %s added screen share!", participantScreenShareAddedEvent.getParticipant().getEndpoint().identifier()));
        }

        @Override
        public void onParticipantScreenShareRemoved(ParticipantScreenShareRemovedEvent participantScreenShareRemovedEvent) {
            Log.d("Room", String.format("Participant %s removed screen share!", participantScreenShareRemovedEvent.getParticipant().getEndpoint().identifier()));
        }

        @Override
        public void onParticipantMuted(ParticipantMutedEvent participantMutedEvent) {
            Log.d("Room", String.format("Participant %s muted!", participantMutedEvent.getParticipant().getEndpoint().identifier()));
        }

        @Override
        public void onParticipantUnmuted(ParticipantUnmutedEvent participantUnmutedEvent) {
            Log.d("Room", String.format("Participant %s unmuted!", participantUnmutedEvent.getParticipant().getEndpoint().identifier()));
        }

        @Override
        public void onParticipantDeaf(ParticipantDeafEvent participantDeafEvent) {
            Log.d("Room", String.format("Participant %s deafened!", participantDeafEvent.getParticipant().getEndpoint().identifier()));
        }

        @Override
        public void onParticipantUndeaf(ParticipantUndeafEvent participantUndeafEvent) {
            Log.d("Room", String.format("Participant %s undeafened!", participantUndeafEvent.getParticipant().getEndpoint().identifier()));
        }

        @Override
        public void onParticipantStartedTalking(ParticipantStartedTalkingEvent participantStartedTalkingEvent) {
            Log.d("Room", String.format("Participant %s started talking!", participantStartedTalkingEvent.getParticipant().getEndpoint().identifier()));
        }

        @Override
        public void onParticipantStoppedTalking(ParticipantStoppedTalkingEvent participantStoppedTalkingEvent) {
            Log.d("Room", String.format("Participant %s stopped talking!", participantStoppedTalkingEvent.getParticipant().getEndpoint().identifier()));
        }

        @Override
        public void onReconnecting(ReconnectingEvent reconnectingEvent) {
            Log.d("Room", "Room reconnecting...");
        }

        @Override
        public void onReconnected(ReconnectedEvent reconnectedEvent) {
            Log.d("Room", "Room reconnected!");
        }

        @Override
        public void onParticipantDisconnected(ParticipantDisconnectedEvent participantDisconnectedEvent) {
            Log.d("Room", String.format("Participant %s disconnected!", participantDisconnectedEvent.getParticipant().getEndpoint().identifier()));
        }

        @Override
        public void onParticipantReconnected(ParticipantReconnectedEvent participantReconnectedEvent) {
            Log.d("Room", String.format("Participant %s reconnected!", participantReconnectedEvent.getParticipant().getEndpoint().identifier()));
        }

        @Override
        public void onRoomRecordingStarted(RoomRecordingStartedEvent roomRecordingStartedEvent) {
            Log.d("Room", "Room recording started!");
        }
    };

    roomCall.setEventListener(roomCallEventListener);
}
```

To get the current event listener, use
the [`getEventListener`](https://github.com/infobip/infobip-rtc-android/wiki/RoomCall#get-event-listener) method:

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    RoomCallEventListener roomCallEventListener = roomCall.getEventListener();
}
```

When event handlers are set up and the Room is joined, there are a few things that you can do with the actual call.
You can find the full list of actions available in
the [`documentation`](https://github.com/infobip/infobip-rtc-android/wiki/RoomCall)

Leaving the room can be done via the [`leave`](https://github.com/infobip/infobip-rtc-android/wiki/RoomCall#leave)
method.
On the side of the other participants,
the [`ParticipantLeftEvent`](https://github.com/infobip/infobip-rtc-android/wiki/ParticipantLeftEvent) event will be
fired upon leave completion.

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    roomCall.leave();
}
```

During the room call, you can also mute (and unmute) your audio,
by calling the [`mute(shouldMute)`](https://github.com/infobip/infobip-rtc-android/wiki/RoomCall#mute) method in the
following way:

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    try {
        roomCall.mute(true);
    } catch (ActionFailedException e) {
        Log.w("Room", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
    }
}
```

On the side of the other participants,
the [`ParticipantMutedEvent`](https://github.com/infobip/infobip-rtc-android/wiki/ParticipantMutedEvent) or
[`ParticipantUnmutedEvent`](https://github.com/infobip/infobip-rtc-android/wiki/ParticipantUnmutedEvent) event will be
fired.

To check if the audio is muted, call the [`muted()`](https://github.com/infobip/infobip-rtc-android/wiki/RoomCall#muted)
method in the following way:

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    boolean isAudioMuted = roomCall.muted();
}
```

During the room call, you can play audio on the speakerphone,
by calling the [`speakerphone(enabled)`](https://github.com/infobip/infobip-rtc-android/wiki/RoomCall#speakerphone)
method in the following way:

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    roomCall.speakerphone(true);
}
```

To check if audio is on the speakerphone,
call the [`speakerphone()`](https://github.com/infobip/infobip-rtc-android/wiki/RoomCall#speakerphone) method in the
following way:

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    boolean isSpeakerphoneEnabled = roomCall.speakerphone();
}
```

In a Room call, multiple participants can turn their camera video on and off.  
In that case, whenever a participant turns their camera on, the `participantCameraVideoAddedEvent` is fired, and in
order to handle the participant's video, You should set up the handler for this event in a similar fashion as the one
for handling remote videos in WebRTC calls:

```java
protected void onCreate(Bundle savedInstanceState) {
    //...
    VideoRenderer participantVideoRenderer = findViewById(R.id.participant_video);
    participantVideoRenderer.init();
    participantVideoRenderer.setScalingType(RendererCommon.ScalingType.SCALE_ASPECT_FIT);
}

@Override
public void onParticipantCameraVideoAdded(ParticipantCameraVideoAddedEvent participantCameraVideoAddedEvent) {
    VideoRenderer participantVideoRenderer = findViewById(R.id.participant_video);
    RTCVideoTrack participantRTCVideoTrack = participantCameraVideoAddedEvent.getVideoTrack();
    participantRTCVideoTrack.addSink(participantVideoRenderer);
}
```

Also, when a participant turns their camera off, the `participantCameraVideoRemovedEvent` is fired.

Participants can also turn their screen share on and off. In that case, we listen
for `participantScreenShareAddedEvent`, and handle it in a similar way as when the participant turns their camera on:

```java

@Override
public void onParticipantScreenShareAdded(ParticipantScreenShareAddedEvent participantScreenShareAddedEvent) {
    VideoRenderer participantScreenShareRenderer = findViewById(R.id.participant_screen_share);
    RTCVideoTrack participantRTCScreenShareTrack = participantScreenShareAddedEvent.getVideoTrack();
    participantRTCScreenShareTrack.addSink(participantScreenShareRenderer);
}
```

When a participant turns their screen share off, the `participantScreenShareRemovedEvent` is fired.

To turn the camera on in a Room call, You can use the
[`cameraVideo`](https://github.com/infobip/infobip-rtc-android/wiki/RoomCall#camera-video) method.

```java
private void example() {
    InfobipRTC infobipRTC = InfobipRTC.getInstance();
    RoomCall roomCall = infobipRTC.getActiveRoomCall();
    try {
        roomCall.cameraVideo(true);
    } catch (ActionFailedException e) {
        Log.w("Room", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
    }
}
```

To turn the screen share on in a Room call, You can use the
[`startScreenShare`](https://github.com/infobip/infobip-rtc-android/wiki/RoomCall#start-screen-share) method.

> Note: Starting from Android 14, screen share must be started from a foreground service. For more information, please
> refer to the [Screen Share](https://github.com/infobip/infobip-rtc-android/wiki/Screen-Share) tutorial.

```java
private void startScreenShare(int resultCode, Intent data) {
    try {
        ScreenCapturer screenCapturer = new ScreenCapturer(resultCode, data);
        RoomCall roomCall = InfobipRTC.getInstance().getActiveRoomCall();
        if (roomCall != null) {
            roomCall.startScreenShare(screenCapturer);
        }
    } catch (ActionFailedException e) {
        Log.e("ScreenShareService", "Failed to start screen share", e);
    }
}
```

To resize the capture whenever the shared content changes - whether due to rotation or a different windowing mode, use
the [`resetScreenShare`](https://github.com/infobip/infobip-rtc-android/wiki/RoomCall#reset-screen-share) method.

### Example

```java
public class MainActivity extends AppCompatActivity {
    @Override
    public void onConfigurationChanged(Configuration newConfig) {
        super.onConfigurationChanged(newConfig);

        // Check for screen size or orientation changes
        if ((newConfig.configChanges & (Configuration.CONFIG_SCREEN_SIZE | Configuration.CONFIG_ORIENTATION)) != 0) {
            RoomCall roomCall = InfobipRTC.getInstance().getActiveRoomCall();
            if (roomCall != null) {
                roomCall.resetScreenShare();
            }
        }
    }
}
```

And to turn the screen share off in a Room call, You can use
[`stopScreenShare`](https://github.com/infobip/infobip-rtc-android/wiki/RoomCall#stop-screen-share) method.

```java
private void example() {
    try {
        InfobipRTC infobipRTC = InfobipRTC.getInstance();
        RoomCall roomCall = infobipRTC.getActiveRoomCall();
        if (roomCall != null) {
            roomCall.stopScreenShare();
        }
    } catch (ActionFailedException e) {
        Log.w("Room", String.format("Failed to execute action. Error: %s", e.getErrorCode().getDescription()));
    }
}
```

Handling local camera video and local screen share is done in the same way as described earlier for the WebRTC call.

### Supported API Levels

The SDK supports Android API Level 21 (Lollipop) and higher.

### Java Compatibility

The SDK source and target compatibility is set to Java 8. Reference the following snippet:

```groovy
android {
    compileOptions {
        sourceCompatibility 1.8
        targetCompatibility 1.8
    }
}
```
