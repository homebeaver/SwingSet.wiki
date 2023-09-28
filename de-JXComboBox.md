<!--- ## JXComboBox --->

Zur `javax.swing.JComboBox<E>` : vielfach wird die einfache, nicht editierbare JComboBox als **Dropdown**- oder **Klappliste** bezeichnet. Im zugeklappten Zustand wird das augewählte Feld mit einem Auswahlknopf angezeigt. Das spart Platz am Bildschirm. Beim Klick auf den Button erscheint die Auswahlliste mit den möglichen Eingaben.

Die editierbare JComboBox erlaubt ein ausgewähltes Feld zu überschreiben. In [dieser Form](#editor) ist es eine Kombination aus Textfeld und Drop-down Liste. Beispiel dazu siehe [swing tutorial](https://docs.oracle.com/javase/tutorial/uiswing/components/combobox.html).

**Klappliste**               | editierbare JComboBox
---------------------------- | ------------------------ 
[[image/EditableComboBoxMenuMetal2.png]] | [[image/UneditableComboBoxMenuMetal2.png]]

#### ComboBoxModel

Der JComboBox Komponente liegt ein Datenmodell `ComboBoxModel<E>` zugrunde. Es ist ein Interface, das  ListModel<E> erweitert, und zwar um die Methoden

- `void setSelectedItem(Object anItem)`
- `Object getSelectedItem()`

Das Interface ist generisch, Methoden sind aber nicht für E, sondern allgemein für `Object` definiert.

#### Renderer

#### Editor


### `JXComboBox<E>`

JXComboBox ist von JComboBox abgeleitet.
Was kann JXComboBox mehr?

#### Highlighter

An enhanced JComboBox that provides the following additional functionality: 

Auto-starts edits correctly for AutoCompletion when inside a JTable.A normal JComboBox fails to recognize the first key stroke when it has been decorated. <<< das stimmt nicht! Mit `swingset.TableDemo` funktioniert es!!!

Adds highlighting support.
