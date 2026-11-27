# Cues and pads

A **cue** stores the lighting setup for a moment in your show. An **effect** (also called a scenario in `.lightshow` files) defines the animation the lights play. You can prepare a gentle look for the audience’s arrival, switch to a wave for the chorus, and recall either cue during the show.

## Create a Welcome cue and a Chorus cue

Try this with the simulator or an output you have already configured. Selecting a cue or clicking **Test pad** immediately changes what the active output plays.

![Setup screen with the run order on the left, the cue name and room layout in the middle, and output and fixture controls on the right](https://raw.githubusercontent.com/wiki/bugounet/lightshow/images/setup.png)

1. Open **Setup**. Under **RUN ORDER**, select your starting cue and click **Duplicate** to keep the original. The copy becomes active and appears immediately after the original. To start with the default settings, use **+ New cue**.
2. Under **CUE NAME**, enter `Welcome`. Below the room layout, set **Tempo source** to **Manual** so you can try the cues without music.
3. Click **Edit the 9 pads** and select pad **6**. Under **PAD 6 · EFFECTS**, select the first entry, or **+ Add an effect** if the pad is empty. Under **Choose from the library**, pick **Slow Dance**. Set **Target** to **All included fixtures** and click **Test pad**.
4. Click **‹ Cues**, then **Duplicate**. Name the second cue `Chorus`. Open **Edit the 9 pads**, select pad **6**, change its first effect to **Wave on Black**, and click **Test pad**. If this effect is already the first effect on another pad in this cue, Lightshow swaps the two pad assignments.
5. Open **Show**. Click **Playing · Chorus ▾** in the upper right and select **Welcome**. The preview returns to **Slow Dance**. Tap `Tab` to advance to **Chorus** and watch the wave travel across the room.

## Choose fixtures and combine effects on a pad

In **Setup**, choose an **OUTPUT**, then a **FIXTURE**. The buttons **✓ Output in cue** and **✓ Fixture in cue** show which output and fixture participate in the current cue. Click either button to toggle it. If you need to add the fixture to its output first, click **Choose devices…**. Once the output is running, **Test fixture · 2 s** helps you identify the physical fixture.

![Pad editor showing the nine pads on the left and the effect and target selectors on the right](https://raw.githubusercontent.com/wiki/bugounet/lightshow/images/pads.png)

To play two effects at once on different fixtures, open **Edit the 9 pads**. Choose a pad, assign its first effect, and set **Target** to one fixture. In the pad’s effects list, choose **+ Add an effect**, select another effect from the library, and give it a different target. Click **Test pad** to play both. If two effects target the same fixture, Lightshow combines their colors by keeping the higher value for each red, green, and blue channel.

**Remove effect** removes the selected additional effect. When the first effect is selected, **Clear pad** clears the entire pad, including all its additional effects.

## Reorder and recall cues

In **Setup**, drag a row under **RUN ORDER** onto another row to change the running order. Click a cue to recall it. In **Show**, click **Playing** to choose any cue. The line below the button tells you which cue is next.

| While the **Show** window has focus | Default shortcut |
| --- | --- |
| Advance to the next cue | Tap `Tab` |
| Open the cue list | Hold `Tab` or press `L` |
| Return to the previous cue | `Backspace` |

At the last cue, use the list to jump back to the beginning. To change these shortcuts, click the gear icon and open **Shortcuts → Show cues**.

## Import a custom effect

![Effect library tab showing the Installed effects list and the Import .lightshow… button](https://raw.githubusercontent.com/wiki/bugounet/lightshow/images/library.png)

1. Get a `.lightshow` file. To try **Aurora**, download the raw [example file](https://github.com/bugounet/lightshow/blob/main/examples/aurore.lightshow).
2. Click the gear icon, open **Effect library**, and click **Import .lightshow…**. Select the file. **Imported · Aurora** confirms that the effect is available.
3. Go back to **Setup → Edit the 9 pads**, select a pad, assign **Aurora**, and click **Test pad**. The palette colors travel from left to right in an eight-beat loop.

Each file must use UTF-8 text, be no larger than 16 KiB, and have a unique effect ID. If you see **ID already in library**, look for the effect under **Choose from the library**. To write your own loop, copy the example and give it a new `id` and name. See the [scenario file format](https://github.com/bugounet/lightshow/blob/main/SCENARIOS.md) for the available fields.

## Save and back up your cues

Lightshow automatically saves the run order and the active cue. Each cue stores its tempo and audio sources, included outputs and fixtures, pad assignments, current effect, and effect settings. All cues share the fixture positions on the room layout.

To make a backup, close Lightshow and open `%LOCALAPPDATA%\Lightshow` in File Explorer. Copy `regie-v1.conf` for the cues and settings, along with the `plugins` folder if you imported custom effects. Pads use the effect IDs in these files to find their assigned effects.
