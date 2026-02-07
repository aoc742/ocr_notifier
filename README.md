# OCR Notifier
This application sends a message when specific text appears on your screen. It uses optical character recognition (OCR) to detect characters (letters, numbers, full sentences) on your monitor and notify you when it detects a match.

## How it works
This application takes a screenshot of your monitor, then uses Windows OCR (which comes with Windows 10/11) to read all text in the screenshot, then checks for a match

Currently supports the following message types:
* SMS Text Message
* Discord
* Telegram
* Alexa 'Notify Me' Skill
* Home Assistant scripts
* Pushover (Thanks @pattont)

## Requirements
1. Windows 10/11
2. Powershell 3.0+ (pre-installed on Windows 10/11)
3. .Net Framework 3.5+ (*usually* pre-installed on Windows 10/11)
4. Set up one or more notification types from the above list.

TODO add support for Mac OS
TODO add support for Linux

## How to use  
Because this takes a screenshot of your monitor, whatever text you want to detect MUST be in the foreground of your monitor. (Text in minimized application does not show up on your screen).

Either click the shortcut or launch the powershell script from command line. Then simply click **Start** to begin scanning for matching text. When a match is found, you will receive a notification, and the application will stop automatically. Alternatively, you may click **Stop** to stop the application.

### Discord Disclaimer
If using the Discord notification type, and you want the notification to be sent to the Discord app on your phone, then the Desktop Discord App on your computer must *not* be running. As of writing this, Discord does *not* send mobile notifications if you are Active in another Discord app. See Dev post [here](https://twitter.com/discordapp/status/720723876934582272) for details. 

My personal workaround to this is to set up a 2nd Discord account. My Desktop Discord app is logged into my main account, and my phone is logged in to the 2nd account that will receive notifications.


## Download / Installation
TODO

## Config/Settings  
TODO add yaml config file with settings for the following:
* Each notification type (sms, discord, etc.)
* Screen detection coordinates
* text to match
* response (message contents) to be received unique for each matched text


### Optional/Advanced Settings:  
TODO default screen detection coordinates should be full screen
TODO add option to select screen that is not the main screen
TODO add option for detection across multiple screens
TODO add option for multiple detection zones (may require 2 separate screenshots)
TODO Add easy way to identify correct X,Y coordinates of your monitor
TODO Add option to select a specific window (similar to OBS's scene selection)
TODO add option to detect minimized applications (not sure how to do this)

1. **Configure your own X,Y Coordinates of your window**      
Everyones monitors are different, so just in case the default screenshot area does not work for you, you can specify your own. 

2. **Screenshot Path**  
TODO add config file option for screenshot path
Set the path to where you would like the temporary screenshot to be saved to.  
By default it goes to your %temp% Directory.  

3. **Screenshot Delay**  
If you would like to change how often the script takes a screenshot and scans, you can enter a different time here in seconds.
Default value: 20 seconds
TODO lower default value to ~5 seconds
