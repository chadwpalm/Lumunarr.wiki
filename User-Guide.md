<img src="https://static.vecteezy.com/system/resources/previews/009/663/747/original/warning-icon-transparent-free-png.png" width=48px align="center"> Lumunarr does not support 1st Generation Hue Bridges

## Installations

If you haven't installed Lumunarr yet, head over to the [installation](https://github.com/chadwpalm/Lumunarr/wiki/Installation) page.

## Setting Up Webhooks

Lumunarr is dependent on the use of webhooks coming from a Plex Media Server to function.

> Currently, the use of webhooks requires a Plex Pass

You must be a Plex Media Server admin to access the webhooks setting on the server. From you Plex settings under your account name, select the **Webhooks** menu item to open up the webhooks page. Click the **Add Webhook** button. You will be prompted to enter a URL. The format for the URL is as follows:

    http://<ip_address>:<port>/webhook

The IP address will be the address where Lumunarr is running. The port number will depend on whether Lumunarr is running natively or within a Docker container. If running natively, the default port will be 3939. If running in a Docker container, the port will be what was set as the _external_ port when the Docker container was initiated. Unless changed this will probably also be port 3939.

It is also important that the URL has /webhook included as that is the landing URL where webhooks are processed within Lumunarr.

Once changes are saved all webhooks will be sent to Lumunarr and will start processing client profiles.

### Troubleshooting

If webhooks are set up but still not working for you, users have pointed out two settings in the Plex Media Server that have allowed them to work.

 1. In Settings/Network (Show Advanced must be active) make sure Webhooks is checked. This allows webhooks to go to external services.
 2. In Settings/General try checking Push Notifications. One user noted that this needed to be checked in order for their webhooks to work.

### Webhooks to Nowhere

Plex webhooks are synchronous in nature and will pause all future webhooks with a timeout period if you have set a webhook URL in your Plex settings that does not go to a valid URL, which is a URL that elicits a response. If you are seeing odd delays between your client's actions, this is most likely the reason why and you should remove any unused webhook URLs.

## First Time Start-Up

### User Interface

To view the Lumunarr user interface, navigate to http://<ip_address_of_server>:3939

> The port may be different if you are using Docker and have reassigned it either in the "Docker run" command or in the Docker Compose file.

### Plex Login

When the application starts up for the first time a new settings file will be created and you will be prompted to sign in with your Plex account.

> All Plex-related information within Lumunarr is driven by the information contained in the Plex account you log in with. This means that Lumunarr will only be able to access Plex clients that have been authorized to your account. These will be clients that you have used your account to log into. Simply put, if you want to control a particular client, you will need to be logged into that client with the same account that you are logged into Lumunarr with.

### Hue Bridge Setup

After logging in to your Plex account, you will be directed to setup your Hue bridge. At this point the **Clients** and **Server** pages will not be accessible since they are dependent on the application being able to talk to the Hue bridge.

You can initiate a search for bridges by pressing the **Search** button. You will then be presented with a list of bridges that were found on your network (or no bridges found if it can't find any).

> It is recommended (but not required) that you assign your Hue bridge with a static IP address in your network router. As of version 1.5.0, Lumunarr will ping the set IP address of your active Hue bridge every 15 minutes to see if it still exists at that address. If it fails, it will search the network to find a Hue bridge with the same bridge ID and reassign the IP address. This will help if you are unable to assign a static IP for the bridge in your router.

Select which bridge you wish to attach to Lumunarr.

> If you are unsure which bridge to choose, the bridge ID should be located on the underside of the bridge.

Once the bridge is selected you will be prompted to link the bridge via the bridge's link button. After clicking the **Press Me** button on the screen you will have 30 seconds to press the link button on the Hue bridge. If you see **Lumunarr is linked to Hue Bridge** that means you have successfully linked the bridge. If at any time you wish to unlink the bridge, go back to the **Bridge** page and click **Remove Bridge**.

## Creating a Client Profile

The **Client** page is where client profiles are created and stored as visual cards which can later be edited or deleted.

The client profile card contains these features:

- On the top right is an "X" that can be used to delete the profile.
- The title of the profile is highest up.
- On the bottom left is the "active" switch. This determines if the profile is active or not. When turned off the profile will be disabled and not actions will take place for that profile.
- The double-square is the "copy" button. This will create a copy the profile, but with (copy) added to the end.
- On the bottom right is the "edit" icon. Click this to edit the profile.

### Add New Profile

To create a new profile, click the card with a plus sign in the middle. A series of selections will appear which you will need to select in order to complete creating the profile.

### Title

This is the title of the client profile. It will be displayed as the title in the client card views.

> The ability to add a title name was added in version 1.5.3. Previous versions used the client name as the title. It will remain that way when updating to version 1.5.3 or about until you edit the profile and alter the title name.

### Client

This is a list of clients that have been authorized by your account. (See [Plex Login](https://github.com/chadwpalm/Lumunarr/wiki/User-Guide#plex-login) section above more more details on authorized accounts).

Clients are displayed in the format: Name (Platform) - Product, Version (Device), Created: (When Created)

Clients are sorted by most recently accessed to least recently accessed (not by date created or first accessed).

### User

Selects the user that will control the Hue lighting on the client device. What you see in this list will depend on your situation:

1. **Typical Plex User**: For the typical user there will be only one name (the person logged into Lumunarr).
2. **Plex Home**: If you have Plex Home set up, you will also see the managed users.
3. **Plex Server Admin**: If you are the admin to a Plex Media Server you will also see the names of all the users that have access to that server. 

Selecting the _Any_ option will prompt you with a warning and ask for acknowledgment before proceeding (See Profile Design Tips below). Selecting _Any_ will allow Hue control from any user account on that client.

### Media Type

Selects the media library type that you wish to control Hue lighting with. The current options are:

* Movies
* TV Show
* Trailers/Preroll
* All

Selecting the _All_ option will prompt you with a warning and ask for acknowledgment before proceeding (See Profile Design Tips below). Selecting _All_ will allow Hue control for all media types on that client.

### Library

If Movie or TV Show was selected as the Media Type, this option will appear which will allow you to pick a library that conforms to that media type. Selecting _All_ will play from any library that conforms to that media type.

> To the right of the library name is the Plex server that the library was created on. This is in case the same library name is used if you run more than one Plex server.

### Room

Hue scenes are grouped together by Rooms and Zones. This selects the Hue room or zone for the scenes that will appear in the trigger selections below.

### Ignore triggers if lights in room are off

If this is checked, the Play, Stop, Pause, and Resume triggers will not work if all of the lights in the selected room are off.

<img src="https://static.vecteezy.com/system/resources/previews/009/663/747/original/warning-icon-transparent-free-png.png" width=48px align="center"> Be aware, if any of your triggers turn the lights off, Lumunarr will not turn them back on unless this is unchecked or you manually turn them on.

### Triggers

The remaining selections assign which Hue scenes are triggered by the Plex client's actions. As of version 1.2.0 you can set the scene to off. As of version 1.5.0 you can select "Restore Pre-Play" in the Stop and Pause triggers. This will restore the lights to the state they were in when Play was pressed. This is achieved by temporarily saving a new scene for the room so that it can be quickly recalled when paused or stopped. The temporary scene is deleted when the media is stopped and the scene is recalled.

* Play
* Pause
* Resume
* Stop
* Scrobble

As of version 1.5.3 you can set a pause delay. This will delay the pause action after receiving the webhook for the selected amount of time unless a resume action happens before the delay time has expired. This delay is intended for users using Plex clients that send out a pause webhook when using the seek feature.

What is Scrobble?

Lumunarr takes advantage of the webhook generated by the [Plex Scrobbler](https://forums.trakt.tv/t/plex-scrobbler/19092). In the media world, a scrobbler is used to send information about what you’re watching, rating, and collecting from Plex to an external source (like Trakt). Since Lumunarr does not need this information, it only utilizes the trigger portion of the Plex Scrobbler.

**The scrobbler webhook is triggered at the point where Plex considers the video marked as played**.

Depending on how your Plex Media Server is set up, the point at which Plex marks a video as played can be one of four places:

* At a selected threshold percentage (the mark at which a certain percentage of the video has been reached)
* At first credits marker position
* At final credits marker position
* Earliest between selected threshold percentage and first credits marker

> Plex introduced credits detection in PMS version 1.31.0. Video played threshold and video play completion behavior can be found in the Settings --> Library section of the Plex Media server settings.

Using credits detection can help create a fun theater experience. See below.

### Scrobble Delay

Plex tends to send out the scrobble webhook a second or two before the credits start (if scrobble is set to credits detection in the Plex Media Server settings). This could potentially spoil a cliff-hanger ending of a TV show, for example. This settings adds an additional delay up to 5 seconds (5000 ms).

### Scene Transition Time

This setting controls the transition duration between scenes, allowing you to choose a time between 0.2 and 10 seconds. This will override any transition time set for the scene on the Hue bridge. Alternatively, selecting 'Default' preserves the existing transition time set on the bridge, such as one configured through another app. If no transition time is specified on the bridge for the scene, Hue's default of 0.4 seconds will apply.

**Local** sets the transition time for that client profile while **Global** uses the time set in the Settings page.

### Schedule

A schedule window can be set as to when Lumunarr will trigger the lights. It may be undesirable to use your lights in the day time. There are four options for setting a schedule:

1. None: There will be no schedule and the scenes will trigger at all times (unless the profile is off, see note below).
2. Global: The schedule for the profile will be based on what is set in the Settings page.
3. Local: The schedule will be based on the times set locally in that profile. An additional set of parameters will appear when this option is set.
4. Sunset/Sunrise: The schedule will be based on the sunset and sunrise times based on the location set in the Settings page. It is important that the location is set there in order for this option to work. If using Docker it is important to set the timezone variable (see [Installation](https://github.com/chadwpalm/Lumunarr/wiki/Installation#usage)).

> Note: The toggle switch on the profile card takes precedence over the schedule. If the profile switch is off it will always be off and override the schedule.

### Profile Design Tips

The three key elements of a profile are the _Client_, _User_, and _Media Type/Library_. You cannot create two profiles that contain all three of the same selections. This would not make any sense as there would be conflicts between them.

You must be careful when choosing _Any_ (for **User**) and/or _All_ (for **Media**). There could be potential conflicts between the profiles resulting in unintended behavior.

For example:

> You create a profile for "My Roku" that uses _Any_ for the **User** and _Movies_ for **Media**, then create a second profile for "My Roku" that uses _Bob_ for the **User** and _Movies_ for **Media**. Since Bob would also fall under the _Any_ selection, both profiles will trigger if Bob is on "My Roku" and watching a movie.

Which profile takes precedence? The backend script will run through the profiles in the order they are shown on the Client page (Left to right, top to bottom). The first profile will be triggered, but the second will then be triggered after, but because it is happening so quickly you will get indeterminate results as to which profile will prevail. This doesn't mean you can't use _Any_ or _All_, but you need to be careful if the other two of the three key elements are being used in another profile.

## Example Profile Setup

One example of Lumunarr usage is to set it up for a "theater" experience. In this example, scene names will be based on brightness levels, but of course any Hue scenes can be used in a real-life scenario. Both profiles use the same client and user in this scenario.
```
**Profile 1**

Client: <Client>
User: <User>
Media: Trailer/Preroll
Play: Medium Brightness
Stop: None
Pause: High Brightness
Resume: Medium Brightness
Scrobble: None
```
```
**Profile 2**

Client: <Client>
User: <User>
Media: Movie
Play: Low Brightness
Stop: High Brightness
Pause: High Brightness
Resume: Low Brightness
Scrobble: Medium Brightness
```

In this scenario, the starting of the trailer brings the lights to half level. Pausing it will temporarily bring up the lights until you resume it. There is no stop scene so the lights won't change between the trailer and the movie. Once the movie starts, the lights will dim down low. Pausing and resuming will bring them up high then low again respectively. Depending on your server settings the light will come back up to medium toward the end of the movie (either at a percentage of the movie watched or when the credits start rolling). Once the movie is over (or stop is pressed) the lights will resume normal illumination.

## Server Page

The **Server** page currently has two sections. These are for server-related behaviors that are not related to media playback. Unlike client profiles which deal with Hue scenes, the server behaviors will use either a single light source or all the lights in a room/zone (same color) as they are meant for alerts.

> Important: In order for server alerts to work, push notifications from the Plex server need to be turned on. Under your Plex server settings, in the **General** page, make sure Push Notifications is checked. This allows the Plex server to send out webhooks pertaining to playback and library statuses.

### Playback Started

This is used for indicating when a user who has library access to the Plex server starts watching media. The current two options are to either turn on a light (or all lights in a room) or to blink a light (or all lights in a room).

* Room: Select the room/zone which the lights in the **Lights** selection will be grouped.
* Light: Select the light you want to turn on or blink. If _None_ is selected then all other options will be grayed out and no lights will be affected. If _All_ is selected all the lights in the room/zone will be affected.
* Behavior: Choose whether the light(s) will simply turn on or blink.
  - Turn on: The light(s) will turn on and stay on. If the light(s) is(are) already on they will change to the color and brightness parameters set below. Lumunarr will not turn it off and will need to be done by external means.
  - Blink: The light(s) will blink a set number of intervals then return to the state they were in before blinking.
* Intervals: Choose how many times the light(s) will blink. This only appears if _Behavior_ is set to _Blink_.
* Color: Choose a color from a pre-set list.
* Brightness: Choose the brightness of the light(s) when turned on or blinked.

### Library New

This section is used to indicate whenever a new media file has been added to the server. All light behaviors are the same as in the *Playback Started* section above.

### Schedule

The server behaviors can be set within a certain schedule. This helps if you don't want the lights to turn on or blink in the middle of the night.

These settings are identical to the client profile schedule settings [above](https://github.com/chadwpalm/Lumunarr/wiki/User-Guide/_edit#schedule).

## Settings Page

The settings page houses the Global Settings and the Geographical Location setting.

### Global Settings

These are the settings that will be used if the settings within the client profiles or settings page are set to **Global**.

#### Scene Transition Time

This setting controls the transition duration between scenes, allowing you to choose a time between 0.2 and 10 seconds. This will override any transition time set for the scene on the Hue bridge. Alternatively, selecting 'Default' preserves the existing transition time set on the bridge, such as one configured through another app. If no transition time is specified on the bridge for the scene, Hue's default of 0.4 seconds will apply.

#### Schedule

A global schedule window can be set as to when Lumunarr will trigger the lights.

### Geographical Location

The sunset/sunrise option grabs the sunset and sunrise times from an external source and is based on geographical location. You must set the latitude and longitude here so that the external source knows where you are located and can grab the appropriate times for that day.

Use the link on the page for LatLong.net to obtain the coordinates for your location. Simply cut and paste the latitude and longitude into the appropriate boxes. Be aware that numbers will be negative in the Southern and Western hemispheres. This is completely fine. The numbers also need to stay in their floating point values obtained from LatLong.net. Degrees, minutes, add seconds will not work.

For example, San Francisco will be somewhere around "37.762488" latitude and "-122.455947" longitude.