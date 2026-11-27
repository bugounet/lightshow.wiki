# Run the lights from Show

Open **Show** in the top bar to play the cue you prepared in **Setup**. **Playing** shows the current cue. On the left, each dot in **Room Preview** shows the color of a fixture in that cue. On the right, the nine pads follow the layout of a numeric keypad, with 1 at the bottom left.

![Show view with the room preview on the left, pads on the right, and palettes and drops along the bottom](https://raw.githubusercontent.com/wiki/bugounet/lightshow/images/show.png)

## Play an effect in time with the music

1. Select **Manual tempo** at the top left to try an effect. Use **−** and **+** to set the tempo in steps of 1 BPM, from 30 to 300 BPM. The four marks below the BPM display show the current beat.
2. Click **Pick effect** and choose **Wave on Color**. Watch the color travel across the room. To send another wave, select the effect again or press its assigned pad.
3. Click **Solar** at the bottom of the window to give the wave a warmer palette. Lower **Color intensity** to bring the palette colors closer to white. At 0%, all palette colors are white.
4. To follow a mix, open the tempo selector again and choose an enabled music source. To play a different cue, click **Playing** and choose its name.

## Choose a look

| Effect | What you’ll see |
| --- | --- |
| **Color Palette** | Colors rotate from fixture to fixture around the center of the room. |
| **Rotation on Black**, **Rotation on Color** | The first palette color rotates over a black or colored background. For the second effect, open **Options → Background color** to choose the background. |
| **Wave on Color**, **Wave on Black** | A wave travels across the room. After it passes, fixtures hold their new color or return to black. To change the direction, click the gear icon, open **Room layout**, and select a **Wave direction**. |
| **Auto Blink** | Each fixture picks a color and brightness on each beat. |
| **Slow Dance** | Four palette colors blend over 32 beats, with a delay from the left side of the room to the right. |
| **Fixed color** | Each fixture holds the color and brightness you assign to it. |
| **Screen** | Each fixture picks up color from its part of a selected screen region. |
| **Blackout** | The background stays black until you select another effect. |

For effects with a **Fade** setting, open **Options**. The percentage is a fraction of one beat. Increase it for a longer transition.

## Set color and brightness

Click **Neon**, **Solar**, **Aurora**, or **Velvet** to change the colors of an effect that uses the palette. To dim the lights while keeping their hues, select **Fixed** next to **Brightness** and drag the slider.

To make brightness follow the music, select **Audio**, then open **Options**. Set **Min.** to the level you want during quiet passages and **Max.** to the brightest level you want to allow. Raise **Sensitivity** for a quicker response to volume changes. To choose the audio source, go to **Setup** and use **Audio reaction** below the room layout.

To set a different color on each fixture, select **Fixed color** and open **Options**. Click a fixture on the layout or select its name in the list. Check its box, then adjust **Hue**, **Saturation**, and **Brightness**. A dimmer-only fixture has a **Brightness** setting. Leave a fixture unchecked to preserve the color it had when the effect started.

## Match the lights to a video

1. Position the video on your desktop, then open **Show → Pick effect → Screen**.
2. Under **Options**, click **Select region…**. Drag from one corner of the video to the opposite corner, then release. Press **Esc** to cancel.
3. Check the region dimensions shown in pixels. Each fixture samples the part of the image that corresponds to its position on the room layout. Increase **Radius** to pick the dominant color from a wider area around each point.
4. Keep the video visible in that position and click **Close ×** to return to the room preview. Select the region again if you move the video.

**Screen** uses audio-driven brightness. If the lights stay black, check the capture region and the **Min.** setting in **Options**. Without an audio signal, the effect uses that minimum brightness.

## Add a spot or a momentary drop

Turn on **Manual Spot** and hover over the room layout to aim the light. Scroll to change its color. Hold **Ctrl** and scroll to change its radius. Hold **Shift** to isolate the spot, then release to bring the background back.

Under **DROPS · HOLD**, hold a button to play an accent in time with the music. Release it to resume the underlying effect. **White** flashes white. **Black** alternates black with the underlying effect. **Monochrome** flashes the reference color shown on the button when you press it. For **Custom color**, click **Set custom color** first and choose the color you want to flash.

## Use keyboard shortcuts

| Action | Default shortcut |
| --- | --- |
| Play an assigned pad | **1** through **9** on the numeric keypad |
| Hold the white, black, monochrome, or custom-color drop | **F1**, **F2**, **F3**, or **F4**, respectively |
| Select a palette | **1** through **4** on the top row |
| Decrease or increase color intensity | **Ctrl + ←** or **Ctrl + →** |
| Decrease or increase fixed brightness | **Ctrl + ↓** or **Ctrl + ↑** |
| Toggle the manual spot | **Space** |
| Go to the next or previous cue | **Tab** or **Backspace** |
| Open the cue list | **L**, or hold **Tab** and release |

Assigned pad and drop shortcuts work even when rekordbox is in the foreground. The other shortcuts in the table work in **Show**. To change a binding, click the gear icon, open **Shortcuts**, choose a group, click the binding, and press the new key combination. **Esc** cancels the change. **×** removes the binding.

![Keyboard binding groups in the Shortcuts tab](https://raw.githubusercontent.com/wiki/bugounet/lightshow/images/shortcuts.png)

To keep an effect on a pad, right-click the pad and select the effect. Clicking an empty pad also opens the assignment menu. **Move to…** swaps the contents of two pads. **Clear this pad** removes its assignment and extra layers. For instructions on layering and importing effects, see [Cues and pads](https://github.com/bugounet/lightshow/wiki/Cues-and-pads).
