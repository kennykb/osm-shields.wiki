# Adding new networks

To add new networks, the following things are required:

## Produce the shield graphics

The shield shape is defined by one or more files in the **templates** directory. Each file there is an SVG that contains text to be substituted. Virtually all of them include one or more of the strings:

* _%num%_ : Will be replaced by the route number
* _%suf%_ : If a shield series renders the suffix of a route number (_e.g.,_ the 'A' in '28A') in a different typeface, or separated from the main number on the shield, or otherwise differently, the suffix is presented here.
* _%mod%_ : This will be replaced by some modifier: commonly these are words such as 'BYPASS', 'BUSINESS', 'LOOP', 'SPUR' or 'TOLL'. For county roads, _%mod%_ will often be the county name. 

It is possible for shield series to invent their own keywords, but these three are the only ones used so far.

Most shield series include multiple templates, with the presence or absence of a suffix, or with route numbers of different widths. A template ending in _2.5 or _3 is for a shield with that many digits. If a shield with _N_ digits contains one or more '1' digits, the number of digits is reduced by 0.5 to account for the fact that in most highway fonts, a '1' is narrower than the other digits.

## Modify routeGraphics.tcl

Once the templates are available, the file, [routeGraphics.tcl](https://github.com/kennykb/osm-shields/blob/master/routeGraphics.tcl) must have the **make_pngs** procedure modified to add the network. Probably the easiest way to do this is to copy the style of another network with similar rendering rules and make appropriate modifications. Each network's rendering rule must at least call **makeSVG** to substitute the _%num%_, _%suf%_, _%mod%_, ... fields, call **makePNGs** to scale the graphics to all the sizes in use, and set the variable 'ok' to 1.

Important service procedures are 

* **findGenericTemplate**, which accepts a template name without any suffix like _2.5_ and a reference number, and finds the narrowest template that will hold the given reference number.
* **stackModifiers**, which is called after **makePNGs**, and handles the route modifiers that go on separate banner signs above the shield. (Most localities do not place modifiers such as 'BUSINESS' or 'TRUCK' on the shield itself, and it's most convenient to add the separate banner signs to the graphic in a single place.

## Networks most needed

As of 2018-08-22, the top twenty networks, in terms of number of distinct routes that belong to them, that do not have templates to render their shields are listed in the following table. Contributing the SVG files to handle these (with the %num%, %suf% and %mod% substituents as needed), even if no programming is done, would be very much appreciated. 

Network | Ways
--------|-----
CA:PEI | 241
US:MT:secondary | 235
US:OH:LUC | 216
CA:NB | 182
US:CA:CR | 167
US:TX:Guadalupe | 157
CA:ON:secondary | 136
CA:NL:R | 135
US:WI:Rustic | 114
US:OH:SUM:Bath | 109
US:OH:MED | 99
US:OH:STA | 96
CA:ON:primary | 86
US:MN:legislative | 81
CA:NS:R | 80
CA:ON:Niagara | 80
US:NJ:CR | 78
US:OH:MED:Sharon | 78
US:TX:Wood | 76
US:MN:Ramsey | 69
