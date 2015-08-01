#  Type-FB Markup  #
SocietML Specification 1.0
Working Draft

---

##  The root element:  ##

The root element of an instance of Type-FB markup is an HTML element with the `data-societml-type` attribute set to `fb`.
Although a particular tag name for the root element of an instance of Type-FB markup is not required by this specification, it is recommended that it be `<blockquote>`.

The root element of an instance of Type-FB markup represents a longform social media post.
Permitted descendant nodes are restricted to only text nodes and `<a>` HTML elements.
`<a>` elements may not be nested.

The root element of an instance of Type-FB markup may be assigned any of the attributes permitted by HTML.
However, a few of these hold special meaning:

-   `data-societml-name` describes the author of the post.
    If not set, it should be interpreted as "A Friend".

-   `data-societml-namesrc` gives the URI of the author's profile page.

-   `data-societml-via` cites a page from which the post content originated

-   `data-societml-viasrc` gives the URI of the page named in `data-societml-via`.
    If `data-societml-via` is not set, this attribute should be ignored.

-   `data-societml-img` gives the URI of a profile picture for the post's author.

-   `data-societml-datetime` gives the date and/or time of the post.
    This should follow the syntax of the `datetime` attribute of the `<time>` HTML element, and should NOT be a duration.
