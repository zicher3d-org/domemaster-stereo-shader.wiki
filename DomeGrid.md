# Introduction #

![](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domegrid/domegrid-controls.png)

The Maya based DomeGrid tool provides a simple hemispherical preview shape that can be used to test the fulldome lens shader. The controls for the DomeGrid are accessed by opening the Outliner and selecting the "domeGrid" transform node.

In the attribute editor, expand the **Extra Attributes** to change the settings.

# DomeGrid Controls #

![](http://www.andrewhazelden.com/projects/domemaster3D/wiki/domegrid/domegrid-attributes.png)

The following settings can be adjusted on the `domeGrid` group node:

- Field Of View
- Dome Radius
- Dome Spans
- Dome Sections
- Display Mode
- Double Sided Shading
- Grid Line Thickness
- Grid Surface Color
- Grid Surface Transparency
- Grid Line Color
- Grid Line Transparency

The **Field of View** control makes it easy to display a dome grid pattern with an arbitrary field of view. You could use a value like 180 degrees for a fulldome shape, 220 degrees for an extended fulldome shape, or 360 degrees for a fully spherical shape.

The **Dome Radius** control allows you to scale the size of the DomeGrid geometry in the viewport.

The **Dome Spans** control adjusts the vertical resolution of the grid shape by adding more rows of detail on the dome grid mesh. The control range is 4-40 spans.

The **Dome Sections** control adjusts the horizontal resolution of the grid shape by adding more columns of detail on the dome grid mesh. The control range is 4-120 sections.

The **Display Mode** can be used to set the DomeGrid to **Off** (a hidden state), a **Wireframe** mode, a **Shaded** mode, or a **Wireframe on Shaded** mode.

The **Double Sided Shading** controls make it possible to look "through" the DomeGrid surface from either the front face or back face view.

The **Dome Line** and **Dome Surface** controls let you adjust the color, transparency, and thickness of the DomeGrid surface group.

The **Grid Line Thickness** value allows you to change the width of the domeGrid stroke lines. This setting controls the a paintFx toon node's stroke attributes. When you scale the **Dome Radius** value you will need to adjust the **Grid Line Thickness** to keep the same apparent stroke width.

The **Grid Surface Transparency** control allows you to have a solid, semi-transparent, or fully transparent grid background. This background color is controlled using the **Grid Surface Color** attribute.

# DomeGrid Example Video #

[http://www.youtube.com/watch?v=5yC4Vw-Asq8](http://www.youtube.com/watch?v=5yC4Vw-Asq8)

This is a preview video that shows a few of the DomeGrid features.