<!--- ## SwingX --->

`org.jdesktop.swingx` is a java package which contains extensions to the 
[Swing GUI toolkit](https://en.wikipedia.org/wiki/Swing_(Java)), including new and enhanced components that provide functionality commonly required by rich, data-centric client applications. The plan was to incorporate these features into the Swing toolkit. But the plan was never realized because the [SwingLabs project](history-of-swinglabs) was closed.

### Painting in AWT and Swing
"where and when to render" by [Amy Fowler](https://www.pushing-pixels.org/2008/05/19/swing-ria-and-javafx-interview-with-amy-fowler.html) (2019-03-04) [link](https://www.oracle.com/java/technologies/painting.html)

### enhanced components (controls, container)

<!--- 

e == enhanced, wenn JXxxx extends Jxxx - TODO Beschreiben was ist die Erweiterung
n == new
d == deprecated
  --->

`org.jdesktop.swingx.XXX`| Demo Kategorie | Bemerkung
---------------------------- | -------------- | ----------- 
[[de-JXApplet]]              |           | d TODO extends deprecated `JApplet`
[[de-JXBusyLabel]]           | DECORATOR | n TODO extends JLabel, ?wieso nicht JXLabel
[[de-JXButton]]              | CONTROL   | e extends JButton , in Demo Vergleich JButton vs JXButto
[[de-JXCollapsiblePane]]     | CONTAINER | n TODO extends JXPanel
[[de-JXColorSelectionButton]]|           | n TODO extends JButton, - kein Demo
[[de-JXComboBox]]            |           | e extends JComboBox<E>
[[de-JXDatePicker]]          | CONTROL   | n TODO extends JComponent, mit `DatePickerUI`
[[de-JXDialog]]              |           | e TODO extends JDialog
[[de-JXEditorPane]]          |           | e TODO extends JEditorPane
[[de-JXErrorPane]]           | CONTROL   | n TODO extends JComponent, erweitert Teil von JOptionPane, mit `ErrorPaneUI`
[[de-JXFindBar]]             |           | n TODO extends JXFindPanel
[[de-JXFindPanel]]           |           | n TODO extends AbstractPatternPanel extends JXPanel
[[de-JXFormattedTextField]]  |           | e extends JFormattedTextField , integrated support for prompts and buddies
[[de-JXFrame]]               |           | e extends JFrame uses `JXRootPane` as its default root pane. 
[[de-JXGradientChooser]]     |           | n TODO extends JXPanel
[[de-JXGraph]]               |           | n TODO extends JXPanel
[[de-JXHeader]]              |           | n TODO extends JXPanel, mit `HeaderUI`
[[de-JXHyperlink]]           | CONTROL   | n TODO extends JButton
[[de-JXImageView]]           | CONTROL   | n TODO extends JXPanel
[[de-JXLabel]]               | CONTROL   | e extends JLabel, supports Painters
[[de-JXList]]                | DATA      | e extends JList<E> , complex component for data 
[[de-JXLoginPane]]           | CONTROL   | n TODO extends JXPanel, mit `LoginPaneUI`
[[de-JXMonthView]]           | CONTROL   | n TODO extends JComponent, mit `MonthViewUI`
[[de-JXMultiSplitPane]]      | CONTAINER | n TODO extends JPanel
[[de-JXMultiThumbSlider]]    | DECORATOR | n TODO extends JComponent, erweitert JSlider, ?ist es nicht ein CONTROL?
[[de-JXPanel]]               | CONTAINER | e extends JPanel
[[de-JXRadioGroup]]          |           | ? TODO extends JPanel
[[de-JXRootPane]]            |           | e extends JRootPane, see `JXFrame`
[[de-JXSearchField]]         |           | n TODO extends JXTextField
[[de-JXSearchPanel]]         |           | n TODO extends AbstractPatternPanel extends JXPanel
[[de-JXStatusBar]]           |           | n TODO extends JComponent, kein Demo
[[de-JXTable]]               | DATA      | E extends JTable, complex component for data
[[de-JXTableHeader]]         | DATA      | e extends JTableHeader, used with `JXTable`
[[de-JXTaskPane]]            | CONTAINER | n TODO extends JPanel
[[de-JXTaskPaneContainer]]   |           | n TODO extends JXPanel
[[de-JXTextArea]]            |           | e TODO extends JTextArea
[[de-JXTextField]]           |           | e TODO extends JTextField
[[de-JXTipOfTheDay]]         | CONTAINER | n TODO extends JXPanel
[[de-JXTitledPanel]]         | CONTAINER | n TODO extends JXPanel
[[de-JXTitledSeparator]]     | DECORATOR | n TODO extends JXPanel
[[de-JXTree]]                | DATA      | e extends JTree
[[de-JXTreeTable]]           | DATA      | e TODO extends JXTable

### new controls

- JXBusyLabel                    - Demo Kat DECORATORS , nicht CONTROLS
- JXColorSelectionButton         - kein Demo
- JXDatePicker                   - CONTROL
- JXErrorPane                    - CONTROL, erweitert Teil von JOptionPane
- JXHyperlink                    - CONTROLS
- JXImageView
- JXLoginPane
- JXMonthView                    - CONTROLS
- JXMultiThumbSlider             - Demo Kat DECORATORS , nicht CONTROLS
- JXStatusBar                    - kein Demo, in DemoJXFrame zum Test eingebaut, ist das eon CONTROL?

### new container

- AbstractPatternPanel  , kein Demo da abstract
- JXCollapsiblePane
- JXFindBar
- JXFindPanel
- JXGradientChooser     , kein Demo
- JXGraph               , Kat GRAPHICS
- JXHeader              , kein Demo
- JXMultiSplitPane
- JXRadioGroup          , kein Demo - ist das ein Container?
- JXSearchField
- JXSearchPanel
- JXTaskPane
- JXTaskPaneContainer   , in JXTaskPane?
- JXTipOfTheDay
- JXTitledPanel
- JXTitledSeparator     , DECORATORS


