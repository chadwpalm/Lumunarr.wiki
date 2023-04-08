## Installation

If you haven't installed HuePlex yet, head over to the [installation](https://github.com/chadwpalm/HuePlex/wiki/Installation) page.

## FIrst Time Start-Up

### Plex Login

When the application starts up for the first time a new settings file will be created and you will be prompted to sign in with your Plex account.

![](https://i.ibb.co/2yLqqLg/Hue-Plex-Login.png)

* All Plex-related information within HuePlex is driven by the information contained in the Plex account you log in with. This means that HuePlex will only be able to access Plex clients that have been authorized to your account. These will be clients that you have used your account to log into. Simply put, if you want to control a particular client, you will need to be logged into that client with the same account that you are logged into HuePlex with.

### Hue Bridge Setup

After logging in to your Plex account, you will be directed to setup your Hue bridge. At this point the **Clients** and **Server** pages will not be accessible since they are dependent on the application being able to talk to the Hue bridge.

You can initiate a search for bridges by pressing the **Search** button. You will then be presented with a list of bridges that were found on your network (or no bridges found if it can't find any).

```
It is recommended that you assign your Hue bridge with a static IP address in your network router. This will prevent HuePlex from failing to work if your bridge's IP address changes. If it does change, you will need to remove and re-add the bridge from the **Bridge** page.
```