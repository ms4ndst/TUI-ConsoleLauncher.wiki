The `reply` command was introduced in t-ui beta 6.5. You can use it to reply from t-ui to some notifications (**not all**) which uses **inline reply**, a new feature that can be used in **Android 5.0+**.

## 0.
Enable [Notifications](https://github.com/Andre1299/TUI-ConsoleLauncher/wiki/Notifications#activation) in t-ui.<br>
Make sure that the app is not excluded.

## 1. Bind
**Bind** the app that you want to reply to with the command:<br>
`$ reply -bind appName`<br><br>
This will assign an ID to the app. Moreover, t-ui will track the notification from this app.<br>
Then, restart t-ui.

## 2. Receive
Wait a notification from the bound app. When you get it, you will be able to verify that it's the right one  with the command:<br>
`$ reply -check appID`<br><br>

Note that you have to use the appID, which is automatically inserted if you click the suggestion that will appear in the suggestion bar. If you disabled suggestions, you can use the package name (you can get it with `$ apps -l appName`). Otherwise, you can get the ID with the command `$ reply ls`.

## 3. Reply
When you get the notification, you can reply with the command:<br>
`$ reply -to appID text`<br><br>

`appID` follows the same rules, as above.