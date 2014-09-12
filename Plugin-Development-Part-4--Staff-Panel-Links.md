### Part 4.  Staff Panel Links

In part 3 we created Staff Panel menu links as follows:

```php
 function createStaffMenu() {
        Application::registerStaffApp ( 'Equipment', 'dispatcher.php/equipment/dashboard/', array (
                iconclass => 'faq-categories' 
        ) );
    }

```

Where first part of the URL for our menu item target was dispatcher.php. This URL can be an internal link or an external link.  If this is an internal link, it will point to a file in the [INSTALL_ROOT]/scp directory. The other part of the URL is /equipment/dashboard/, which are parameters to the dispatcher that will allow us to properly route the requests.  More information on dispatching and routing can be found here:

**[Part 6 Dispatcher and Routing](Plugin-Development-Part-6-Dispatcher-and-Routing)**

***

**[Part 1 Getting Started](Plugin-Development-Part-1-Getting-Started)**

**[Part 2 Configuration Page](Plugin-Development-Part-2-Configuration-Page)**

**[Part 3  Plugin Class](Plugin-Development-Part-3--Plugin-Class)**

**[Part 4  Staff Panel Links](Plugin-Development-Part-4--Staff-Panel-Links)**

**[Part 5 Signals](Plugin-Development-Part-5-Signals)**

**[Part 6 Dispatcher and Routing](Plugin-Development-Part-6-Dispatcher-and-Routing)**