## AutoComplete
 
AutoComplete ist eine Klassengruppe im ``autocomplete`` package (functionality for text components and combo boxes).
- [(wikipedia)Autovervollständigung](https://de.wikipedia.org/wiki/Autovervollst%C3%A4ndigung) vs [Autokorrektur](https://de.wikipedia.org/wiki/Autokorrektur)

```java
package org.jdesktop.swingx.autocomplete;

import ...

final class AutoComplete {

    static class InputMap extends javax.swing.InputMap ...
    static class FocusAdapter extends java.awt.event.FocusAdapter ...
    static class KeyAdapter extends java.awt.event.KeyAdapter ...
    static class PropertyChangeListener implements java.beans.PropertyChangeListener ...
    static class SelectionAction implements Action ...
```

Static classes are basically a way of grouping classes together in Java. Java doesn't allow you to create top-level static classes; only nested (inner) static classes.

Das AutoComplete-Feature hat zwei Auspägungen

* strict
* non-strict

`AutoCompleteDemo` zeigt beide Feature Auspägungen indem `AutoCompleteDecorator.decorate` benutzt wird:

```java
...
    private JComboBox<String> strictComboBox, nonStrictComboBox;
...    
        strictComboBox = new JComboBox<String>();
        nonStrictComboBox = new JComboBox<String>();
...        
        strictComboBox.setModel(new ListComboBoxModel<String>(names));
        nonStrictComboBox.setModel(new ListComboBoxModel<String>(names));
...        
        AutoCompleteDecorator.decorate(strictComboBox);
        
        nonStrictComboBox.setEditable(true); // damit wir non-strict eingeschaltet
        AutoCompleteDecorator.decorate(nonStrictComboBox);
```
        