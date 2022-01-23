# `EmblaCarousel`
The `EmblaCarousel` is a container component for holding slides that can be cycled through. Basic slides can be created with the `EmblaSlide` component as children of the `EmblaCarousel` container. 

---

# `EmblaSlide`
This component features a predominant image and a section for content. The component has two properties, `imgSrc` and `imgAlt`. The content section is applied via the components children as to be very customizable.
> The `imgAlt` property should always be included for accessibility.

### Creating a Slide
```JavaScript
<EmblaCarousel>
    <EmblaSlide imgSrc="{location}" imgAlt="Alternate text.">
        <h1>Fear Factory</h1>
        <p>Game Description</p>
        <button>More Info</button>
    </EmblaSlide>
</EmblaCarousel>
```
> Note: NextJS serves static files directly from the `public` folder. When adding the relative path to the `imgSrc` property, don't include the public folder.