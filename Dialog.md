Dialog appears when doing a long press on EditText field. It can be moved around the screen or expanded in order to get more options.

![Dialog inline normal](http://i.imgur.com/ePdeg85.png "Dialog inline normal")

Once expanded it has following options:
- **List** of available data for the **selected** EditText id. By clicking on each item user can change selected EditText text.
- **Close** button
- **Collapse** button (dialog is back to initial state)
- **Settings** button; Opens FillTheForm app
- **Speed mode** button; available from v0.3.0; It is used for switching between normal and fast mode.

![Dialog explained](http://i.imgur.com/uTGsXYh.png "Dialog explained")

###Speed modes
- **Normal mode** - User needs to do long press to select EditText.  
![Dialog mode normal](http://i.imgur.com/f22ZzPg.png "Dialog mode normal")

- **Fast mode** - User need to do long press only on first EditText in order to show the Dialog. When dialog is visible it is enough to change focus to another EditText. New EditText will be selected and filled with appropriate data. This enables the user move much faster through the app.  
![Dialog mode fast](http://i.imgur.com/3vVjgpK.png "Dialog mode fast")
![Dialog expanded mode fast](http://i.imgur.com/i4WORMy.png "Dialog expanded mode fast")

###Profile selection
When user has used the data from certain **profile** and then selects another EditText: newly selected EditText will be filled with appropriate data from the **last used** profile.  
This is visible on FillTheFormSample Demo video: https://www.youtube.com/watch?v=72GlWpKDbKk&feature=youtu.be