JXLoginPane ist von JXPanel, das wiederum von JPanel abgeleitet. 

JXLoginPane is a specialized JPanel that implements a Login dialog with 
support for saving passwords supplied for future use in a secure manner. 
LoginService is invoked to perform authentication and optional PasswordStore can be provided to store the user login information.

[[image/JXLoginPane.png]]

## Banner

``BasicLoginPaneUI.getBanner()`` : Creates default 400x60 Image banner 

## BannerText

- i18n value : aus ``LoginPane_de.properties``
- font und andere props in ``LoginPaneAddon``:

```java
protected void addBasicDefaults(LookAndFeelAddons addon, DefaultsList defaults) {
...
	defaults.add("JXLoginPane.bannerFont", new FontUIResource("Arial Bold", Font.PLAIN, 36));
```

## ab 1.6.8-SNAPSHOT

```java
    private JXPanel banner;
    private ImagePainter imgPainter;
    private TextPainter txtPainter;

    private String bannerText;
```

### bugs

- L&F change resets initial settings! [#16](../issues/16) - solved
