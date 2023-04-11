## Installation

If you haven't installed HuePlex yet, head over to the [installation](https://github.com/chadwpalm/HuePlex/wiki/Installation) page.

## FIrst Time Start-Up

### Plex Login

When the application starts up for the first time a new settings file will be created and you will be prompted to sign in with your Plex account.

> All Plex-related information within HuePlex is driven by the information contained in the Plex account you log in with. This means that HuePlex will only be able to access Plex clients that have been authorized to your account. These will be clients that you have used your account to log into. Simply put, if you want to control a particular client, you will need to be logged into that client with the same account that you are logged into HuePlex with.

### Hue Bridge Setup

After logging in to your Plex account, you will be directed to setup your Hue bridge. At this point the **Clients** and **Server** pages will not be accessible since they are dependent on the application being able to talk to the Hue bridge.

You can initiate a search for bridges by pressing the **Search** button. You will then be presented with a list of bridges that were found on your network (or no bridges found if it can't find any).

> It is recommended that you assign your Hue bridge with a static IP address in your network router. This will prevent HuePlex from failing to work if your bridge's IP address changes. If it does change, you will need to remove and re-add the bridge from the **Bridge** page. The application's ability to detect a change in your bridge's IP address and adjust it in the config file will be added in a future release.

Select which bridge you wish to attach to HuePlex.

> If you are unsure which bridge to choose, the bridge ID should be located on the underside of the bridge.

Once the bridge is selected you will be prompted to link the bridge via the bridge's link button. After clicking the **Press Me** button on the screen you will have 10 seconds to press the link button on the Hue bridge. If you see **HuePlex is linked to Hue Bridge** that means you have successfully linked the bridge. If at any time you wish to unlink the bridge, go back to the **Bridge** page and click **Remove Bridge**.

## Creating a Client Profile

The **Client** page is where client profiles are created and stored as visual cards which can later be edited or deleted.

### Add New Profile

To create a new profile, click the card with a plus sign in the middle. A series of selections will appear which you will need to select in order to complete creating the profile. 

#### Client

This is a list of clients that have been authorized by your account. (See [Plex Login](https://github.com/chadwpalm/HuePlex/wiki/User-Guide#plex-login) section above more more details on authorized accounts).

Clients are displayed in the format: Name (Platform), Created: <When Created>

Clients are sorted by most recently accessed to last recently accessed.

#### User

Selects the user that will control the Hue lighting on the client device. What you see in this list will depend on your situation:

1. **Typical Plex User**: For the typical user there will be only one name (the person logged into HuePlex).
2. **Plex Home**: If you have Plex Home set up, you will also see the managed users.
3. **Plex Server Admin**: If you are the admin to a Plex Media Server you will also see the names of all the users that have access to that server. 

> Currently, HuePlex can only access a Hue bridge that is on the same network. Sometime in the future HuePlex will be updated to include the use of bridges outside of the network. This will allow your Plex Server users outside of the network to be able to control their Hue lights.

#### Media

