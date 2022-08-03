<!--- ## JXTipOfTheDay --->

Provides the "Tip of The Day" pane and dialog.

Tips are retrieved from the org.jdesktop.swingx.tips.TipOfTheDayModel. 
In the most common usage, a tip (as returned by org.jdesktop.swingx.tips.TipOfTheDayModel.Tip.getTip()) 
is just a String. 

However, the return type of this method is actually Object. Its interpretation depends on its type: 

- **Component** : The Component is displayed in the dialog. 
- **Icon** : The Icon is wrapped in a JLabel and displayed in the dialog. 
- **others** : The object is converted to a String by calling its to String method. The result is wrapped in a JEditorPane or JTextArea and displayed. 

JXTipOfTheDay finds its tips in its org.jdesktop.swingx.tips.TipOfTheDayModel. Such model can be programmatically built using org.jdesktop.swingx.tips.DefaultTipOfTheDayModel  and org.jdesktop.swingx.tips.DefaultTip butthe org.jdesktop.swingx.tips.TipLoader provides a convenient method to build a model and its tips from a java.util.Properties object. 

### Example

Let's consider a file tips.properties with the following content: 

```
 tip.1.description=This is the first time! Plain text.
 tip.2.description=<html>This is <b>another tip</b>, it uses HTML!
 tip.3.description=A third one
```
 
 
To load and display the tips: 

```java
 Properties tips = new Properties();
 tips.load(new FileInputStream("tips.properties"));
 
 TipOfTheDayModel model = TipLoader.load(tips);
 JXTipOfTheDay totd = new JXTipOfTheDay(model);
 
 totd.showDialog(someParentComponent);
```
 
Additionally, JXTipOfTheDay features an option enabling the end-user to choose to not display the "Tip Of The Day" dialog. 
This user choice can be stored in the user java.util.prefs.Preferences but JXTipOfTheDay also supports custom storage through the org.jdesktop.swingx.JXTipOfTheDay.ShowOnStartupChoice interface. 

```java
 Preferences userPreferences = Preferences.userRoot().node("myApp");
 totd.showDialog(someParentComponent, userPreferences);
```
 
In this code, the first time showDialog is called, the dialog will be made visible and the user will have the choice to not display it again in the future (usually this is controlled by a checkbox "Show tips on startup"). 
If the user unchecks the option, subsequent calls to showDialog will not display the dialog. 
As the choice is saved in the user Preferences, it will persist when the application is relaunched.

### Demo

[[image/JXTipOfTheDay.PNG]]

Das Demo zeigt zwei Metal Varianten von [JXTipOfTheDay](https://homebeaver.github.io/swingx-core/apidocs/org/jdesktop/swingx/JXTipOfTheDay.html)

1. `TipOfTheDay` als `JXPanel` (Titel: "#1 Demonstrates ...")
1. `TipOfTheDay` als [modaler](https://de.wikipedia.org/wiki/Dialog_(Benutzeroberfl%C3%A4che)#Modale_und_nichtmodale_Dialoge) `JDialog` (Titel: "Tipp des Tages")

(en) : [Modal window](https://en.wikipedia.org/wiki/Modal_window)

### PLAF Addons und UI keys 

Es gibt zwei Implementierungen: [BasicTipOfTheDayUI](https://homebeaver.github.io/swingx-core/apidocs/org/jdesktop/swingx/plaf/basic/BasicTipOfTheDayUI.html) und die Subklasse [WindowsTipOfTheDayUI](https://homebeaver.github.io/swingx-core/apidocs/org/jdesktop/swingx/plaf/windows/WindowsTipOfTheDayUI.html)

- "swingx/TipOfTheDayUI" 
- "TipOfTheDay.tipFont" : font das Labels "Wussten Sie schon...?"
- "TipOfTheDay.font" : font des Tipp Textes
- "TipOfTheDay.background" : konstant Color.WHITE , Color.GRAY in Windows UI
- "TipOfTheDay.icon" : 
- "TipOfTheDay.border" : 

      defaults.add(JXTipOfTheDay.uiClassID, BasicTipOfTheDayUI.class.getName());
      defaults.add("TipOfTheDay.font", getFontUIResourcet("TextPane.font"));
      defaults.add("TipOfTheDay.tipFont", getFontUIResourcet("Label.font"));
      // TODO getSafeColor, aber was ist Colorkey?
      defaults.add("TipOfTheDay.background", new ColorUIResource(Color.WHITE)); //  LIGHT_GRAY statt .WHITE
      defaults.add("TipOfTheDay.icon",
              LookAndFeel.makeIcon(BasicTipOfTheDayUI.class, "resources/TipOfTheDay24.gif"));
      Color bittersweet = new Color(0xFF6666);
      Color lineColor = new Color(117, 117, 117); // 757575 Grey
      defaults.add("TipOfTheDay.border", new BorderUIResource(BorderFactory.createLineBorder(bittersweet)));
