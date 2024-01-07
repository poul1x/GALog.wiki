# Quick start

Welcome to the GALog user manual! 

## Before getting started

Before getting started prepare your device to work with galog:

1. Enable [developer mode](https://developer.android.com/studio/debug/dev-options) on your device
2. Enable [USB-debugging](https://developer.android.com/studio/debug/dev-options#Enable-debugging)
3. Connect your phone to the PC

## Using GALog

Using GALog is simple and straightforward.

Press `Ctrl+N` (⌘+N on Mac) to open capture pane (fig.1) which displays a list of applications installed on the device. Search desired app with search input, which is under app list, then select the app with a mouse click and click _select_ button to start capturing its log output.

<div align="center">
<img src="https://github.com/poul1x/galog/assets/31695750/51fd7ece-cf61-4b5d-abb4-e55ab1c32c1b" align="center" alt="capture pane" height="400"/>
</div> <p align="center">Figure 1 - Capture pane</p>

> [!TIP]
> You can use `<mouse double click>` on application name instead of `<mouse click> + <select button click>`



At the top you can see the device serial and action to run which defaults to "Run app". Next to the buttons you can see a "reload packages" button. This one reloads the packages list and is used to avoid capture pane reopening when something gets wrong with fetching packages.


