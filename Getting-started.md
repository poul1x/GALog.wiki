## Before getting started

Before getting started, prepare your device to work with GALog:

1. Enable [developer mode](https://developer.android.com/studio/debug/dev-options) on your device.
2. Enable [USB-debugging](https://developer.android.com/studio/debug/dev-options#Enable-debugging).
3. Connect your phone to the PC via USB cable.

## Using GALog

Using GALog is simple and straightforward. Let's see how to start log capture.

### Capture Pane

The *Capture Pane* (fig. 1) displays a list of applications installed on the device.

<div align="center">
<img src="https://github.com/poul1x/galog/assets/31695750/51fd7ece-cf61-4b5d-abb4-e55ab1c32c1b" align="center" alt="capture pane" height="400"/>
</div> <p align="center">Figure 1 - Capture Pane</p>

#### Select the desired app

To select the desired App, do the following:
1. Click on **Capture** -> **New** in the menu bar at the top to open the Capture Pane.
2. Use the search input, located under the app list, to find your desired app.
3. Click on the app with the mouse, then click the **Select** button to start capturing its log output.

> [!TIP]
> Instead of clicking the **Select** button, you can use `<mouse double click>` on the application name.

The process can be sped up with the use of the keyboard:
1. Press `Ctrl+N` (`⌘+N` on Mac) to open the Capture Pane.
2. Press `Ctrl+F` to focus on the search input and start entering the app name.
3. Press `TAB` to switch to the app list and use ↑ and ↓ arrows to select the desired app.
4. Press `Enter` to initiate the capture of the app's log output.

> [!TIP]
> When the focus is on the search input, pressing the ↑ and ↓ arrows automatically switches to the app list.

> [!TIP]
> If only one app remains in the app list during the search phase, you can press `Enter` to start log capture without switching to the app list.

#### Select the desired app from APK file

If you don't know the application name but have an APK file, use the **From APK** button to automatically deduce the application name and start log capture.

#### Use another device

If you have many devices connected, you can switch between them using the **Device** dropdown.

#### Use another action

The **Action** dropdown defines whether to launch the application or not before starting the capture.

#### Reload packages

Sometimes issues may arise, causing GALog to be unable to retrieve the app list. To allow for easy retries without reopening the capture pane each time, the **Reload packages** button has been added.

## Log Messages Pane

The *Log Messages Pane* (fig. 2) displays the captured log output. Log messages appear as table rows, each with a specific background color corresponding to the message log level. Additionally, GALog shows its own messages on the pane, indicating app/process start/exit.

<div align="center">
<img src="https://github.com/poul1x/galog/assets/31695750/9f6c6ca4-0d76-45cc-8469-9bc8a8992300" align="center" alt="log messages pane" height="400"/>
</div> <p align="center">Figure 2 - Log Messages Pane</p>

### Message filtering

GALog has a feature called *Message Filtering Mode* (fig. 3) which allows to filter messages by content and jump to the original location of the filtered message.

<div align="center">
<img src="https://github.com/poul1x/galog/assets/31695750/1d0a4fbc-9f74-4cd3-a684-86d1e9442c65" align="center" alt="message filtering mode" height="400"/>
</div> <p align="center">Figure 3 - Message Filtering Mode</p>

The basic usage of the Message Filtering Mode is as follows:
- Click on **Capture** -> **Find** in the menu bar at the top to enable Message Filtering Mode.
- Fill the search input that appears at the bottom with some input, and click on the **Search** button.
- Double-click on any filtered message to jump to its original location.
- You're now out of the filtering mode. Explore the log messages around.
- Press the `ESC` key to return back to the filtering mode.
- Explore other search results
- ...
- Press the `ESC` key to return back to the filtering mode.
- Press the `ESC` again to exit the Message Filtering Mode.

> [!TIP]
> Instead of clicking the **Select** button, you can press `Enter` directly from the search input.

> [!TIP]
> Instead of double-clicking on a filtered message, you can switch to the filtered messages list as you would with the app list in the Capture Pane and press `Enter` to jump to the original message location.

### Stopping log capture

To stop log capture, click on **Capture** -> **Stop** in the menu bar at the top. All captured messages will remain in the log messages pane.

### Saving log capture to file

To save the captured log output, click on **Capture** -> **Save** in the menu bar at the top. The output is saved in the [brief](https://developer.android.com/tools/logcat#outputFormat) format and can be later read using **Capture** -> **Open**.

### Enable/Disable live reload

The live reload feature is intended to automatically refresh the log messages pane upon app restart, clearing outdated content. It's enabled by default but can be disabled by clicking on **Capture** -> **Live Reload**.

### Enable/Disable highlighting

For enhanced readability, the log message highlighting feature has been added. It allows to change the formatting or text color of the message part that matches a specific regex and is enabled by default. However, the regex may be inaccurate or matches may overlap, resulting in inconsistent highlighting. Therefore, this feature can be manually disabled by clicking on **Capture** -> **Text Highlighting**.

### Show/Hide line numbers

This is an optional feature to show or hide log line numbers. It's disabled by default, but can be enabled with clicking on **Capture** -> **Show line numbers**.

## Log Message View Pane

The Log Message View Pane (fig. 4) is designed to display log messages that are too long to fit into the GALog window. Additionally, this pane provides a button to copy the log message to the clipboard.

<div align="center">
<img src="https://github.com/poul1x/galog/assets/31695750/1bfe29fe-6c29-4c65-9c5e-e44d0d87b5f3" align="center" alt="Log message view pane" height="400"/>
</div> <p align="center">Figure 4 - Log Message View Pane</p>

To open the Log Message View Pane, select the message and press `Enter` or double-click on it.

> [!TIP]
> Once the Log Messages View Pane is opened, you can press the `Enter` button to copy the log message to the clipboard.

## Highlighting rules

TODO