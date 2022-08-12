<!--- ## JXTitledPanel --->

A special type of Panel that has a Title section and a Content section. 
The screenshot compares a JXTitledPanel with a swing TabbedPane (in the background):

[[image/JXTitlePaneVsTabbedPane.png]]

- you see the current Card (selected Content Container)
- with a Title decorated with arrow icons to navigate
- there are four Cards in the example

The following properties can be set with the UIManager to change the look and feel of the JXTitledPanel: 
- JXTitledPanel.titleForeground is white
- JXTitledPanel.titleBackground
- JXTitledPanel.titleFont is set to "Button.font"
- JXTitledPanel.titlePainter is set to a acyclic Gradient Paint, the color depends on current LAF  
- JXTitledPanel.captionInsets ??? not implemented
- JXTitledPanel.rightDecoration : icon to navigate to next card
- JXTitledPanel.leftDecoration : icon to navigate to next card
