<!--- ## JXPanel --->

JXPanel ist von JPanel abgeleitet. 

An extended JPanel that provides additional features. 

### Scrollable

JXPanel is Scrollable by default. It provides reasonable implementations of allof the interface methods. In addition, it supports the setting of common scrolling approachesdefined in ScrollableSizeHint. 

### Alpha Support

JXPanel has full alpha-channel support. This means that the JXPanel can be made fully or partially transparent. This means that the JXPanel and all of its children will behaveas a single paint at the specified alpha value. 

Cauton: 
best practice is to use either alpha support or opacity support, but not both. 
See the documentation on the methods for further information. 

### Painter Support

JXPanel has support for Painters. 

A painter example, this following code will show how to add a simple painter: 

 JXPanel panel = new JXPanel();
 panel.setBackgroundPainter(new PinstripePainter());


