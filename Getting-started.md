## Before getting started

Before getting started, prepare your device to work with galog:

1. Enable [developer mode](https://developer.android.com/studio/debug/dev-options) on your device.
2. Enable [USB-debugging](https://developer.android.com/studio/debug/dev-options#Enable-debugging).
3. Connect your phone to the PC via USB cable.

## Using GALog

Using GALog is simple and straightforward. Let's see how to start log capture.

### Capture pane

The Capture pane (fig. 1) displays a list of applications installed on the device.

<div align="center">
<img src="https://github.com/poul1x/galog/assets/31695750/51fd7ece-cf61-4b5d-abb4-e55ab1c32c1b" align="center" alt="capture pane" height="400"/>
</div> <p align="center">Figure 1 - Capture pane</p>

#### Select the desired app

To select the desired App, do the following:
1. Click on **Capture** -> **New** in the menu bar at the top to open the capture pane.
2. Use the search input, located under the app list, to find your desired app.
3. Click on the app with the mouse, then click the **Select** button to start capturing its log output.

> [!TIP]
> Instead of clicking the **Select** button, you can use `<mouse double click>` on the application name.

The process can be sped up with the use of the keyboard:
1. Press `Ctrl+N` (`⌘+N` on Mac) to open the capture pane.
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

## Log messages pane

Log messages pane (fig. 2) displays captured log output

<div align="center">
<img src="https://github.com/poul1x/galog/assets/31695750/9f6c6ca4-0d76-45cc-8469-9bc8a8992300" align="center" alt="log messages pane" height="400"/>
</div> <p align="center">Figure 2 - Log mesages pane</p>


### Message filtering

### Stopping log capture

### Saving log capture to file

### Enable/disable live reload

### Enable/disable highlighting

### Show/hide line numbers

## Log message view pane

## Highlighting rules

TODO