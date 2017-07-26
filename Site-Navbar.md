Per the [ISU Theme components](https://www.theme.iastate.edu/components/), this theme includes the red Site Navbar. The Site Navbar is the red header at the top of every page and includes the ISU wordmark, site title, seach, and site links.

## Regions and Blocks
This Site Navbar contains two Regions which should contain the required Blocks
* Header First
    * Site Branding (System Block)
* Header Section - appears on the left
    * Search (Forms - comes with Drupal 8 installation)
    * Site Links (Menu - must be created)

### Site Branding
This is a System block. The styling comes from the theme, and the content is collected in Configuration > System > Basic site settings

### Search
This Block is included with Drupal 8. Click 'Configure' and uncheck 'Display title'

### Site Links
This is a Menu Block, and intended to highlight 1-3 important utility links. This menu is optional.

To create a menu: 
1. Structure > Menus > + Add Menu
2. Name the menu Site Links. The machine name must be site_links
3. + Add Link. No more than three links are recommended

To place the menu:
1. Structure > Block Layout
2. Click on 'Place Block' next to Header Second
3. Find 'Site Links' and 'Place Block'
4. Uncheck 'Display title' and 'Save block'





