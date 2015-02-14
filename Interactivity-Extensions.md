# Interactivity Extensions

This page describes an experimental feature of CoCoViLa Scheme Editor that enables the use of interactive extensions of visual classes. This feature introduces a new mode of Scheme Editor (called "use") that disables normal editing behaviour and delegates mouse click event processing to (optional) extension scripts. The mode can be switched from the palette. Extension scripts are stored in files named <VisualClassName>.js in the package directory.

This feature is not yet available in the official releases. The source code that implements this feature is in a separate branch, hence a development environment is needed for experimenting with this feature.

Get the source
---

> git clone git://github.com/CoCoViLa/CoCoViLa cocovila

> cd cocovila

> git checkout origin/InteractivityExtension

Build
---

> ant -f src/build.xml generate-spec-parser

Run
---

> ant -f src/build.xml run-se

Write extension scripts
---

Extension scripts can be written in JavaScript and are executed with the Java embedded JavaScript engine (Rhino, Nashorn). The script context includes some pre-defines variables for interacting with the external, see the documentation section below.

Usage and Examples
---

Add an object of a visual class that has an extension script defined to the scheme. Select the black arrow from the palette that switches the editor to the "use" mode. Now click on the object and the script gets executed. Potential error messages from the script execution are displayed on the console. When the extension script is modified, the new version is loaded and executed on the next mouse event. For returning from the "use" mode, push any other button on the palette.

The following script results in a dialog window:

```JavaScript
    var dialog = javax.swing.JOptionPane;
    if (dialog.showConfirmDialog(
        null, "Run? " + obj.getName() + " " + (event.x - obj.x) + ", " + (event.y - obj.y), "Run",
            dialog.YES_NO_OPTION) == dialog.YES_OPTION) {
        scheme.run();
    }
```

![](https://sourceforge.net/p/cocovila/wiki/InteractivityExtensions/attachment/ei-popup.png)

Note that the full Java SE API can be used from the scripts, see: <http://www.oracle.com/technetwork/articles/java/jf14-nashorn-2126515.html>.

API Documentation
---

Global objects:
  * obj - scheme object that received the event (<http://www.cs.ioc.ee/cocovila/api/ee/ioc/cs/vsle/api/SchemeObject.html>)
  * scheme - scheme (<http://www.cs.ioc.ee/cocovila/api/ee/ioc/cs/vsle/api/Scheme.html>)
  * event - mouse event (java.awt.event.MouseEvent)


Missing Functionality and Requests for Enhancement
---

If you know a way to improve this feature, please let the CoCoViLa developers know!