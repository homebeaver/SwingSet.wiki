<!--- ## LookAndFeel--->

Class `javax.swing.LookAndFeel`

LookAndFeel, as the name implies, encapsulates a look and feel. Beyond installing a look and feel most developers never need to interact directly with LookAndFeel. In general only developers creating a custom look and feel need to concern themselves with this class. 

Swing is built upon the foundation that each JComponent subclass has an implementation of a specific ComponentUI subclass. The ComponentUI is often referred to as "the ui", "component ui", or "look and feel delegate". The ComponentUI subclass is responsible for providing the look and feel specific functionality of the component. For example, JTree requires an implementation of the ComponentUI subclass TreeUI. The implementation of the specific ComponentUI subclass is provided by the LookAndFeel. Each JComponent subclass identifies the ComponentUI subclass it requires by way of the JComponent method getUIClassID. 

Each LookAndFeel implementation must provide an implementation of the appropriate ComponentUI subclass by specifying a value for each of Swing's ui class ids in the UIDefaults object returned from getDefaults. For example, BasicLookAndFeel uses BasicTreeUI as the concrete implementation for TreeUI. This is accomplished by BasicLookAndFeel providing the key-value pair "TreeUI"-"javax.swing.plaf.basic.BasicTreeUI", in the UIDefaults returned from getDefaults. Refer to UIDefaults.getUI(JComponent) for details on how the implementation of the ComponentUI subclass is obtained. 

When a LookAndFeel is installed the UIManager does not check that an entry exists for all ui class ids. As such, random exceptions will occur if the current look and feel has not provided a value for a particular ui class id and an instance of the JComponent subclass is created. 

... TODO übersetzen

Die nachfolgende Abbildung zeigt das plattformübergreifende Metal L&F mit den Themen STEEL und OCEAN und andere javax-L&Fs. Die Windows L&Fs steht nur unter dieser Plattform zur Verfügung, das gilt auch für *nix Plattformen und das CDE/Motif L&F.

[[image/LookAndFeel-swingx.PNG]]

### package  `javax.swing.plaf`

Provides one interface and many abstract classes that Swing uses to provide its pluggable look-and-feel capabilities. Its classes are subclassed and implemented by look and feel UIs such as Basic and the Java look and feel (Metal). This package is only used by developers who cannot create a new look and feel by subclassing existing look-and-feel components (such as those provided by the javax.swing.plaf.basic and javax.swing.plaf.metal packages). 

### package  `javax.swing.plaf.basic`
Provides user interface objects built according to the Basic look and feel. The Basic look and feel provides default behavior used by many look and feel packages. It contains components, layout managers, events, event listeners, and adapters. You can subclass the classes in this package to create your own customized look and feel.

### package  `javax.swing.plaf.metal`
Provides user interface objects built according to the Java look and feel (once codenamed Metal), which is the default look and feel.

### Steel + Ocean

### package  `javax.swing.plaf.nimbus`
Provides user interface objects built according to the cross-platform Nimbus look and feel.

Nimbus uses instances of the [Painter](https://docs.oracle.com/en/java/javase/17/docs/api/java.desktop/javax/swing/Painter.html) interface to paint components. With each Swing component it associates a foreground and a background Painter, and there may be several painters for different component states.