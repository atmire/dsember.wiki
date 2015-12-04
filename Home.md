# Prototype UI challenge questions

## Customization Capabilities
> A new DSpace UI should allow for the following common UI customization options. _Based on your prototype, please either show an example of how these may be achieved in this UI platform or describe them via documentation_.

> Show or describe how an administrator would be able to easily adjust the site wide theme layout based on local design/needs. Specifically, show or describe how the following changes might be achieved:

> 1) How would someone change the colors, fonts, sizes of the site? (e.g. css changes)

* See [the theming section on README.md](https://github.com/atmire/dsember#theming)

> 2) How would someone modify the sitewide header/footer? (e.g. to change logo, title, etc)

  * override dsember-core's version of the template in the dsember app:
    * In the dsember directory, run the ember generator to generate the appropriate template:
      * e.g. for the header: `ember g template partials/-header`
    * Copy the contents from [the dsember-core version](https://github.com/atmire/dsember-core/blob/master/addon/templates/partials/-header.hbs), and edit as needed.

> 3) How would someone adjust the navigation bar to appear on left or right?

  * override [dsember-core's application template](https://github.com/atmire/dsember-core/blob/master/addon/templates/application.hbs) in the dsember app and change `row-offcanvas-left` in to `row-offcanvas-right`
  * something like this can of course be made configurable in environment.js if this prototype goes in to production.

> 4) How would someone change the location of the breadcrumb trail (e.g. from header to footer)?

  * override [dsember-core's application template](https://github.com/atmire/dsember-core/blob/master/addon/templates/application.hbs) in the dsember app and move the `{{bread-crumb-trail}}` component to its desired position

> 5) How would someone display additional metadata fields on the Item view page? For example, displaying “dc.publisher” on the default Item view site wide?

  * In the dsember app, create a new compontent, that extends [dsember-core's FieldValueSectionComponent](https://github.com/atmire/dsember-core/blob/master/addon/components/items/simple/field-value-section.js), and set ['dc.publisher'] as the value for the fields property, similar to the [date-section component](https://github.com/atmire/dsember-core/blob/master/addon/components/items/simple/date-section.js) for example.
    * `ember g component items/simple/publisher-section`
    * note that this will also create a handlebars file for the new component, but that can safely be discarded if the way the dc.publisher section is rendered on the item page doesn't need to differ from the other sections.

> 6) How would someone add new links or an entire section to the navigation menu (e.g. links to other university pages)?

  * In the dsember app, extend the application controller with a version that adds an extra [SidebarSection object](https://github.com/atmire/dsember-core/blob/master/addon/utils/sidebar-section.js) to the sidebarSections array. 
  * For an example see the [following gist](https://gist.github.com/artlowel/eacbfb25f85c26827315).
  * Note that you can call `this._super()` in a computed property to get the result of the computed property you're extending, in this case the sidebarSections that were already present in the parent version.
  * You can add any type of component to the sidebar. The default is simple-section, the component that renders the menu's you see in the sidebar, but you can set the `componentName` property of the SidebarSection object to something else. That way you can for instance add a share widget to the sidebar, without having to modify the sidebar's template.
  * To make the process of adding extra sections more convenient I was thinking of creating a SidebarService that would allow you to add sections from anywhere in the app or addons, but I didn't have the time to put this in to practice.
  * Of course, for the use case of static links at the bottom of the menu, a less technically-minded DSpace admin could also override [the sidebar template](https://github.com/atmire/dsember-core/blob/master/addon/templates/components/side-bar.hbs) and plunk down some html underneath the `{{each}}` loop.