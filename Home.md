Storykit is a framework designed to make regular pages—blog posts, articles—more versatile and visually richer. 

This assumes the following:

* You have a fixed-width layout where all of the main content is inside one primary container, and that container is centered, and the width of that container is specified by `$LAYOUT__mainContent-width` in your `config.scss` file
* You are using the mixins included in [buildkit](https://github.com/csilverman/buildkit) (which is a mess right now—I'm assuming nobody else is looking at this)