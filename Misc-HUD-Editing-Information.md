# Element Positioning
* xpos/ypos/wide/tall are controlled by units, not actual screen pixels
* xpos is dependent on user resolution
* ypos is always 480 units
* Elements are moved from the top left corner of their box (depending on pin type, pinned elements may move differently than this)

## Quick Reference

### Normal Value
* xpos: Value moves from **left** to **right**
* ypos: Value moves from **top** to **bottom**

### r (reverse) Value
* xpos: Value moves from **right** to **left**
* ypos: Value moves from **bottom** to **top**

### c (center) Value
* xpos: Value moves from the center of the screen from **left** to **right**
* ypos: Value moves from the center of the screen from **top** to **bottom**

### s (scale) Value
* xpos: Value moves based on a **percentage** of the **total size of its parent** (e.g., its wide value)
* ypos: Value moves based on a **percentage** of the **total size of its parent** (e.g., its tall value)

## Test Element
```
	"Test Element"	
	{
		"ControlName"		"ImagePanel"
		"fieldName"		"Test Element"
		"xpos"			"0"
		"ypos"			"0"
		"zpos"			"0"
		"wide"			"100"
		"tall"			"100"
		"autoResize"		"0"
		"pinCorner"		"0"
		"labeltext"		""
		"visible"		"1"
		"enabled"		"1"
		"fillcolor"		"bh_Theme_BG20"
		"image"			""
		"paintbackgroundtype"	"0"
    }
```
* Given the above test element, the images below show how changes solely to the `xpos` and `ypos` values affect it. 
* This element is not nested within another element (which would make that element this one's "parent"). Because of this, the "parent" of this `"Test Element"` is the actual screen space.

## xpos: 0, ypos: 0
* Normal value
* xpos: Value moves from **left** to **right**
* ypos: Value moves from **top** to **bottom**
![0 0](https://user-images.githubusercontent.com/509599/96358467-5b80dd00-10bc-11eb-9ddb-94cb39370518.png)

## xpos: 0, ypos: 479
* This shows how y-based screen space is fixed to 480 units
* ypos: 479 equates to only showing one unit's worth of pixels in the bottom left
![0 479](https://user-images.githubusercontent.com/509599/96358506-c29e9180-10bc-11eb-98f1-39bb36598236.png)

## xpos: r0, ypos: r0
* r-value: the "r" refers to (in my head) "reverse"
* xpos: Value moves from **right** to **left**
* ypos: Value moves from **bottom** to **top**
* Element not visible and appearing just off-screen in the bottom right
![r0 r0](https://user-images.githubusercontent.com/509599/96358609-f928dc00-10bd-11eb-90c9-e13a1ba3d1a4.png)

## xpos: r100, ypos: r100
* Element is now visible because we've told it to move the size of its wide/tall value
![r100 r100](https://user-images.githubusercontent.com/509599/96358591-c7177a00-10bd-11eb-8086-5dd63b6277b3.png)

## xpos: c0, ypos: 240
* c-value: the "c" refers to "center"
* ypos 240 (480 total y-based screen space divided by 2) places the element in the center of the screen
![c0 240](https://user-images.githubusercontent.com/509599/96358539-1dd08400-10bd-11eb-8bbb-aeaadfed299c.png)

## xpos: c0, ypos: c0
* No change between ypos: 240 and ypos: c0
![c0 c0](https://user-images.githubusercontent.com/509599/96358566-7869e000-10bd-11eb-8917-4ea82262fe32.png)

## xpos: c-50, ypos: c-50
* Centers the element, and then moves the element by 50 units (half of its wide and tall value, thus centering it
![c-50 c-50](https://user-images.githubusercontent.com/509599/96358568-80298480-10bd-11eb-8a61-0764c64d22b0.png)

## xpos: cs-0.5, ypos: cs-0.5
* s-value: the "s" refers to "scale"
* Centers the element, and then moves the element by 50% of its parent (in this case, wide and tall)
![cs-0.5 cs-0.5](https://user-images.githubusercontent.com/509599/96358576-9afbf900-10bd-11eb-81f0-1aeb56faa765.png)
