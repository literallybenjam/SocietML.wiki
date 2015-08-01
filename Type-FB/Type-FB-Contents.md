#  Type-FB Markup  #
SocietML Specification 1.0<br>
Working Draft

---

##  Post contents:  ##

The child nodes of a Type-FB root element which are do not make up a [link preview](Type-FB-Previews) are its *contents*.
These nodes have special syntax and semantics, depending on their type:

###  text nodes  ###

White-space is collapsed for text-node children of a Type-FB root element, except for line-breaks, which are preserved.
Additionally, two or more line-breaks inside of a text-node represent a new paragraph.

###  `<a>` nodes  ###

`<a>` nodes may only contain text-node children.
White-space is collapsed, including line-breaks.
