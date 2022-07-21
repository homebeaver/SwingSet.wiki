## de-trident

## Trident animation library

`package org.pushingpixels.trident` von Kirill Grouchnikov(https://www.pushing-pixels.org/about-kirill) dient zum Erstellen von Animationen in Java. 

Stichworte:
- timeline : eine Zeitskala für die Animation [0..1] mit Beginn bei 0 und Ende bei 1
- timeline duration : Dauer der Animation in msec
- timeline pulse / point : ein Ereignis während der Animation auf der Zeitskala
- timeline play : 
- timeline state :
- timeline property : ein Objekt mit setter `public void setValue(float point)`
- timeline listener :

Note that while the number of timeline pulses is directly proportional to the timeline duration, the actual number of pulses, as well as the intervals between each successive pair of pulses depends on the current load of the system and the virtual machine. As such, the application code must not make any assumptions about when the timeline pulses will happen, and how many pulses will happen throughout the duration of the timeline.

## timeline property

Nehmen wir an wir wollen eine App zum Lichteinschalten erstellen. Zunächst ganz einfach:

- Bildschirm ist dunkel
- App wird gestartet : Bildschirm ist hell, man sieht den Desktop

Das ist ohne Animatiion. Mit Animation geht das Lichteinschalten langsamer. Wie beim Dimmer.

- Die Animation dauert 1 Sekunde, timeline duration = 1000
- Der Bildschirm/Desktop bekommt einen schwarzen pane davorgesetzt, `Color.BLACK` , nicht durchsichtig, `alpha=255`
- `Color.alpha=0` bedeutet voll transparent, also das Licht ist an
- Ein Dimmerprogramm, der per Reglerbutton für alpa bedient wird gibt es schon, z.B. `PaintPickerDemo`
- wir wollen aber einen animierten Dimmer ohne Schieberegler

Unser AnimatedDimmer property muss die `setValue`-Methode für timeline anbieten und darauf eine Dimmerfarbe erzeugen:

    float alpha = 0f.
    Color color = Color.BLACK; // Dimmerfarbe, inital == Licht aus
    public void setValue(float newValue) {
        this.alpha = newValue;
        Color(255, 255, 255, (int)(alpha*255+0.5));
    }


### PaintPickerDemo

Die drei Screenshots zeigen den alpha Schieberegler und die Vorschau mit dem Ergebnis

Licht aus: | alpha = 66%: | Licht an:
------------ | ------------- | -------------
[[image/PaintPickerDemoBLACK.PNG]] | [[image/PaintPickerDemoAlpha66.PNG]] | [[image/PaintPickerDemoAlpha0.PNG]]

### AnimatedDimmer

Den Kern der Klasse `AnimatedDimmer`, deren Instanz die timeline property ist,  haben wir oben erstellt.
Die Methode `setValue` können wir auch `setAlpha` nennen.
Jetzt muss sie noch mit der timeline verknüpft werden:

        AnimatedDimmer dimmerProperty = new AnimatedDimmer();
        Timeline timeline = new Timeline(dimmerProperty);
        timeline.setDuration ...
        timeline.addPropertyToInterpolate("value", 0.0f, 1.0f);
        System.out.println("default Duration = " + timeline.getDuration());
        //timeline.play();
        timeline.playReverse(); // von 1 nach 0
        
TODO

TODO