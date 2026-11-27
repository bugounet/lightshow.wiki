# Music sources and lighting outputs

The tempo source sets the beat. Audio reaction lets an effect respond to the sound level. A lighting output sends the resulting colors to your lights. At first launch, Lightshow walks you through sources and outputs. To revisit either page later, click the gear in the upper-right corner.

## Choose a music source

1. On the **Sources** page, find the input you want to use. Click **Disabled** to switch it to **Enabled**, then select the Windows device that carries the sound.
2. Choose that input under **Tempo source**. Play a track and check the level meter and status message in the input's row.
3. In **Setup**, use **Audio reaction** below the room layout to select the signal that controls the current cue's sound-reactive effects. Leave it set to **Tempo source** to use the same signal for both. To follow the beat from rekordbox while reacting to sound in the room, enable **Microphone** on the Sources page, then select it under **Audio reaction**.

![Music source settings with the rekordbox, Spotify and microphone inputs and the tempo source selector](https://raw.githubusercontent.com/wiki/bugounet/lightshow/images/sources.png)

| Source | What to select and what to expect |
| --- | --- |
| **rekordbox** | Enable Ableton Link in rekordbox and select the Windows output carrying your master mix in Lightshow. A connected Link peer supplies the tempo and beat position. While waiting for a peer, Lightshow tries to estimate the beat from the audio on that output. |
| **Spotify** | Play a track on this PC and select the Windows output where you hear it. Lightshow listens to all audio routed to that device. Audio analysis works without a Spotify API connection. |
| **Microphone** | Under **Windows input**, select the microphone you want to use. Play music near the microphone and check that the meter moves. |
| **Manual tempo** | Choose this for a steady beat independent of the music. In **Show**, use **−** and **+** next to the BPM display to adjust the tempo from 30 to 300 BPM in steps of one. |

To also display Spotify track information, register an app in the Spotify developer dashboard and add the redirect URI `http://127.0.0.1:53682/callback/`. In PowerShell, open the Lightshow project directory and run `.\scripts\Connect-Spotify.ps1 -ClientId YOUR_CLIENT_ID`, substituting your Spotify app's client ID. Authorize access in the browser. If Lightshow was already listening to Spotify, switch to another source and back. [Spotify setup instructions and dashboard link](https://github.com/bugounet/lightshow#initial-configuration)

## Try four virtual lights

In the first-run wizard, click **Next**, then **Use simulation** and **Finish**. The room layout shows four virtual lights. To start the simulator in a later session, open **Effect outputs**, choose **Simulation**, then click **Start**. On this page, each output starts independently, so you can use multiple outputs together.

![The simulator running with Front right, Rear right, Rear left, and Front left included](https://raw.githubusercontent.com/wiki/bugounet/lightshow/images/simulation.png)

## Connect a Philips Hue Bridge

1. Connect the PC and Hue Bridge to the same network. Before pairing, place the official root certificate for your bridge in `%LOCALAPPDATA%\Lightshow\Hue\roots.pem` under the Windows account that runs Lightshow. Keep the complete PEM block. The project instructions include the copy commands and a link to the official certificates. [Prepare the Hue certificate](https://github.com/bugounet/lightshow#connect-a-physical-hue-bridge)
2. Under **Effect outputs**, select **Philips Hue**. Click **Configure Hue zones**, then **Find bridges**. Choose your bridge and press its physical round button. The wizard retries pairing every five seconds.
3. Select an existing Entertainment area or click **Create Light Show area**. When creating or editing an area, choose one to ten compatible lights and click **Save area**. This updates the area on the bridge.
4. To use additional lights outside that area, open **Ambient lighting**. These lights work best for colors and slow fades. For more than ten beat-synchronized lights, use **Add a bridge** and select an Entertainment area on the second bridge. Each bridge can play one area at a time.
5. Return to **Effect outputs**, check the lights you want under **Devices included in the room layout**, and click **Start**. If you later change the area or its lights, return here to start the output again.

![Philips Hue Bridge setup wizard in Lightshow](https://raw.githubusercontent.com/wiki/bugounet/lightshow/images/hue.png)

## Identify a light in the room

In **Setup**, select an **OUTPUT**, then a **FIXTURE**. If **Start output to test** appears, click it. Click **Test fixture · 2 s**. A color fixture turns blue for two seconds so you can identify it in the room. Drag its dot on the room layout to match its physical position. Waves and rotations use this layout.

If the test works but the light stays dark during the show, check for **✓ Output in cue** and **✓ Fixture in cue** in the current cue. Click **Include output** or **Include fixture** to enable either one. The checklist in **Effect outputs** determines which fixtures are available to all cues.

## Add an external output

If a device vendor supplies a Lightshow output plugin, install its executable and place its `.json` manifest in `%LOCALAPPDATA%\Lightshow\plugins\effects`. Restart Lightshow. Open **Effect outputs**, select the plugin, click **Refresh devices**, check the devices you want, and click **Start**. If the plugin provides settings, click **Configure** followed by the plugin's name.

The manifest tells Lightshow which program controls the hardware. To add a lighting effect to a pad, import a `.lightshow` file through **Effect library**. The plugin reference includes an example manifest for a second simulator output. [Effect output plugin reference](https://github.com/bugounet/lightshow/blob/main/CONTRAT-SORTIES-EFFET.md#install-an-instance)

## Troubleshooting

| What you see | What to check |
| --- | --- |
| The source shows **Ready**, but the meter stays at zero. | Select it under **Tempo source** or **Audio reaction** for the current cue. Play music on the selected device. If you recently connected a different device, click **Refresh inputs** and select it. |
| The rekordbox row shows **Link waiting for a peer**. | Check that Ableton Link is enabled in rekordbox. Check the audio meter separately to see whether the master mix is reaching Lightshow. |
| The Hue Bridge does not appear. | Check that the PC and bridge are on the same network. The bridge list refreshes every ten seconds. If the bridge appears but certificate validation fails, check the location and contents of `roots.pem`. |
| A fixture is missing from the room layout. | Under **Effect outputs**, select its output, click **Refresh devices**, and check the fixture. For Hue, also check the selected Entertainment area or the **Ambient lighting** list. |
