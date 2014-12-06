For rule sets with multiple selectors put each selector on its own line:
```
.foo,
.bar {
  display: block;
}
```

<hr>

Use dashes for class names
```
.social-actions { ... }
```

<hr>

Consult a friend if you think you have a need to use an ID for styles.

<hr>

The root element of context-specific stylesheets should immediately scope down to the element being styled. This is to prevent styles from creeping into unpredictable places. In the following example the thing being styled is the story; the modal itself should never be getting additional rules here.

e.g. `stories-modal.css`

##### Good
```
.modal section.story {
  margin-top: 10px;
}
```

##### Bad
```
.modal {
  section.story {
    margin-top: 10px;
  }
}
```

<hr>

`main` and the primary `header` and `footer` should be children (i.e. direct descendants) of an element that has the class `_chase`. The `_chase` class should **never** be used except to define selectors for the primary `header` and `footer`. Do not use more than one `main`.

<hr>

Re-usable components that aren't intended for layout should avoid default styles that affect the space around them. Leave spacing rules to be defined by the context where the component is being used. If you find that there is a common pattern for a given component, it's likely that the context can be abstracted so you DRY.

<hr>

The internal layout of re-usable components should **not** be changed directly by contexts in which they appear. In other words, if you need to, eg, hide part of some component in certain contexts, don't define that rule in the context. Define it as a class owned by the component, and implement that class in the markup for the context.

##### Bad
```
article.series .story .desc {
  display: none;
}
```

##### Good
```
.story.summary .desc {
  display: none;
}

<article class="series">
  <section class="story summary">
    ...
  </section>
</article>
```

<hr>

Colors used in rule sets should always be application-specific, rather than raw values (e.g. hex, rgba(), etc), or pre-defined swatches (e.g. $orange).

<hr>

Avoid deep nesting unless absolutely necessary. Don't be overly zealous in terms of theoritcal situations. If a given DOM subtree realistically only has one `<time>` tag, define its rule set as shallow as possible, even if it actually has many ancestor. Use comments to help keep things organized if you think it's necessary.

<hr>

It's okay to userp a meaningful tag in specific contexts that has no existing function. Don't invent a class for a `<ul>` element if it's the only `ul` element in that scope and there's little risk of another one being introduced. If that happens down the road it can be resolved then.

<hr>

Files that contain more than one large set of rules for distinct purposes are good candidates for being split up into multiple files.

<hr>

Try to keep the apparent rendered result of stylesheets and the structure as close as possible. If you find that you are layering and faking things, eg nested elemnts that need to work to appear as though they are floating on the background, see if there's a better way of handling things. Favor adding a wrapper over extremely clever styles that are hard to maintain.

<hr>

Be purposeful when adding spacing that isn't easily associated with a given element. Padding within or margin around an image is generally obvious. With dead space bewteen a header and some content it's less obvious what's creating the space. In general ambiguous space will come from the context, not a re-usable element or base style.

If some container has spacing, even of various sizes, at all screen sizes, generally it would make sense for the container to be responsible for that spacing.

If some container is, for example, enforcing padding at the bottong of the container, any element that *could* be the final element should avoid having bottom spacing. If you need to create space between several elements, have each element be responsible for its own headroom, that way if one or more were to disappear the container's spacing is in tact, as well as the inter-element spacing.

<hr>

Article designs are generally considered to be unique. Common components and styles should be used when possible, but there may be significant differences to accomodate different designs. Favor what looks best, even if is different than a similar case in a different article.

<hr>

It's safer to use longhand forms of properties in screen size-specific stylesheets, so you don't accidentally override a value that you aren't actually trying to affect.

<hr>

Except for classes associated with documents (e.g. .story, .series, etc) classes shouldn't care what kind of element they are being applied to. If you find that, for example, the `.share` class is being used frequently on many different kinds of elements and those elements are not similar, it is ideal to reduce the use of that class; create another class.

<hr>

When construction stylesheets for non-default screen sizes be careful to nest overriding rule sets the same way the corresponding rule set was nested in the default stylesheet. Differences in nesting can cause the styles to be ignored.

<hr>

`.content` will always be in `article`, and `.main` and `.asides` will always be in `.content`. You should never need to make a selector with more than one of those (unless you are selecting a specific article class).

<hr>

Shared page layouts (such as .gallery) generally should not care what content ends up inside. Care should be taken that any styles defined on the layout (such as headers) have **no** impact on the content.