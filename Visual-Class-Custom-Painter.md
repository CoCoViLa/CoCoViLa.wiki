It is possible to create a custom painter to a visual class aka class painter that overwrites the graphics defined in the package xml file.

Create a .java file with the visual class name extended with Painter. The class must extend ClassPainter from package ee.ioc.cs.vsle.vclass and override a method paint(Graphics2D graphics, float scale){}

When a classpainter exists the default graphics from the package xml is ignored, except in case of relclasses where during the object drawing (both ends are not connected) the default is used.

You can always draw the default graphicks from a custom painter by executing 
vclass.drawClassGraphics(graphics, scale);

