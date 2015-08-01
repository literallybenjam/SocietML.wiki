#  Type-FB Markup  #
SocietML Specification 1.0<br>
Working Draft

---

##  Link previews:  ##

A link preview is defined by setting the `data-societml-title` and/or `data-societml-img` attributes on an `<a>` child (the *preview element*) of a Type-FB root.

If `data-societml-img` is set, its value should be the URI for a link preview image.
If `data-societml-title` is set, its value should be the title of the linked page, and the text content of the preview element should provide a description.
Additionally, the `data-societml-author` attribute, if set, can provide an author for the linked page.
If `data-societml-title` is not set, the text content of the preview element must be ignored, and the `data-societml-author` attribute must be treated as though it were missing..

Only one link preview can be defined for any given Type-FB root.
If a link preview has already been defined, any further `<a>` elements with `data-societml-title` and/or `data-societml-img` set must be interpreted as though those attributes were missing.
