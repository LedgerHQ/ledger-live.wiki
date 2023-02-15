# Table of contents
  * [**_Adjust integration_** 🠒 Installs data analytics](#---adjust-integration-------installs-data-analytics)
  * [**_Segment integration_** 🠒 General use analytics](#---segment-integration-------general-use-analytics)
    + [Debugging Analytics with the in-app Analytics Console](#debugging-analytics-with-the-in-app-analytics-console)
  * [How to implement a tracking plan from its specification (Segment)](#how-to-implement-a-tracking-plan-from-its-specification--segment-)
    + ["screen" events](#-screen--events)
    + ["track" events](#-track--events)

___ 

We use a lightweight opt-out analytics layer composed of different APIs and SDKs.

These tools are targeted towards internal contributors only or with

## **_Adjust integration_** 🠒 Installs data analytics

  Several dev environments are available to track installs of apps
  Debug, Staging and Prod

  In order to log events add this to your target build dot-env file

  ```
  DEBUG_ADJUST_LOGS=true
  ```

  For more details on how to work with the SDK check the adjust doc [here](https://github.com/adjust/react_native_sdk)

## **_Segment integration_** 🠒 General use analytics

in order to track events we use segment API with specific react API

```js
import { Track, TrackScreen } from "../analytics";
import Button from "./Button";

...
<Track
  onMount
  event={`Event - ${data}`}
  eventProperties={{ myData: data }}
/>
<TrackScreen category="ScreenCategory" name="FirstScreen" />
<Button onPress={callback} event="button_click" eventProperties={{ myData: data }} />
...

```

`Track` helps track events that can be linked to a component lifecycle.

`TrackScreen` tracks mount events on a page with a formatted category (section of the app) and screen name.

`Button` helps track click/press events with event and eventProperties props.

### Debugging Analytics with the in-app Analytics Console

In order to debug locally the events that are being sent to Segment, go to `Settings > Debug > Configuration > Show analytics console` or add this to your local dot-env file:
  ```
  ANALYTICS_CONSOLE=1
  ```

This will display an analytics console in an overlay.
It shows all the segment events that get dispatched.

You can toggle the analytics console visibility by tapping on the floating button, there are three modes:
- transparent overlay: to see events coming in as you interact with the app
- opaque: to have a clear view on the list of events, that you can scroll through. This mode also displays some options for the console. And you can click on each event to see the extra properties attached to it.
- hidden: to use the app without having the UI being masked by the analytics console.


Video here:
https://user-images.githubusercontent.com/91890529/219014185-1de8495c-e517-4800-96a8-bdc9bc07103e.mp4

<img width="1074" alt="Screenshot 2023-02-15 at 12 24" src="https://user-images.githubusercontent.com/91890529/219014803-0a218531-8efb-445d-9488-606fb3ee3e68.png">



## How to implement a tracking plan from its specification (Segment)

There are two types of events that you will find in a tracking plan specification: `screen` and `track`.
This is a small abstraction over generic segment events, in the ends they are just events that will have a different naming:
  - `screen` events all have an event name like `"Page ..."`
  - `track events` have a event name like `button_clicked`.

### "screen" events

These are events that should be emitted once when a given part of the UI is mounted (generally a whole screen, but it can be a smaller part of a screen).

<img width="1046" alt="Screenshot 2023-02-15 at 11 51 29" src="https://user-images.githubusercontent.com/91890529/219008389-c38a5818-6203-436a-95fa-2faa9526f265.png">

To track "screen" events, in 99% of cases just use the `TrackScreen` event with the `category` property:

```jsx
import TrackScreen from "path/to/TrackScreen"
// ...
function SomeComponent() {
 return (
  <>
   <TrackScreen category={screenName} /> // in our example above, category="Set up Ledger Stax: Step 1 device paired"
   <TheRestOfYourComponent />
  </>
 );
}
```
The event will be dispatched automatically when the `TrackScreen` component gets mounted. So be careful to put it in a place where it won't be remounted several times in a row for instance.

ℹ️ **NB: you don't have to set the `"source"` event property yourself** as it will be automatically set to the value of the previous `screen` event event's name.

### "track" events

These are events that should be emitted on user actions (e.g. button click).

<img width="1048" alt="Screenshot 2023-02-15 at 11 51 50" src="https://user-images.githubusercontent.com/91890529/219010168-979770a9-2152-438f-8f29-768308730f1d.png">

To track "track" events, you can use these, by order of preference:

- If it's a Button press:
```jsx
import Button from "path/to/wrappedUi/Button"
function SomeComponentWithAButton() {
 return (
  <>
    <Button
      onPress={whatever}
      event={"button_clicked"}
      eventProperties={{propA: value1, propB: value2}} // in our example above eventProperties={{button: "language", screen: "Set up Ledger Stax: Step 1 device paired"}}
    />
  </>
 );
}
```
- If it's a Link press
```jsx
import Link from "path/to/wrappedUi/Link"
function SomeComponentWithALink() {
 return (
  <>
    <Link
      onPress={whatever}
      event={"button_clicked"}
      eventProperties={{propA: value1, propB: value2}}
    />
  </>
 );
}
```

- If it's something else:
```jsx
import {track} from "path/to/segment"

function SomeComponent() {
 const handleUserAction = () => {
  const eventPropertiesFromTheSpec = {
    button: "language",
    screen: "Set up Ledger Stax: Step 1 device paired",
  }
  track("button_clicked", eventPropertiesFromTheSpec)
 }
 return <Whatever onUserAction={handleUserAction} />;
}
```
