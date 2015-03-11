It is possible to create a custom painter to a visual class aka class painter that overwrites the graphics defined in the package xml file.

Create a .java file with the visual class name extended with Painter (eg having a visual class MyClass.java create a MyClassPainter.java). The class must extend ClassPainter from CoCoViLa package ee.ioc.cs.vsle.vclass and override a method paint(Graphics2D graphics, float scale){}

When a class painter exists the default graphics from the package xml is ignored, except in case of rel-classes where during the object drawing (both ends are not connected) the default is used.

You can always draw the default graphics from a custom painter by executing 
vclass.drawClassGraphics(graphics, scale);

