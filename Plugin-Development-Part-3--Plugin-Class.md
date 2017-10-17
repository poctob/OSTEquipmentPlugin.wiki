### Part 3.  Plugin Class

This is the meat and potatoes of your plugin.  In this class you should define all initialization information for your plugin and bootstrap any other files that you may have.  If you recall, in Part 1, we defined our plugin file and class as

```php
'plugin'='equipment.php:EquipmentPlugin'
```
So we need create a new file named equipment.php and define new class within that file EquipmentPlugin.  EquipmentPlugin must extend Plugin class which is defined in [INSTALL_ROOT]/include/class.plugin.php file.

The least required for a plugin to function is roughly this:

```php
<?php
 class EquipmentPlugin extends Plugin {
	function bootstrap(){
		// Now, what do we want to do? 
		error_log("Hello Server logs, from our example Plugin!");
	}
 }
```
You can define a config class, however, if your plugin only does one thing, then the plugin enable/disable is the same as the checkbox, so you don't need it. If you do need to use the config, then you'll be wanting to read those values.

```php
<?php
require_once ('config.php');// Ensure the config is loaded first

 class EquipmentPlugin extends Plugin {

	var $config_class = 'EquipmentConfig'; // Tell the plugin system how to find our config

	function bootstrap(){
		// Fetch the config from the parent Plugin class
		$config = $this->getConfig();

		// Fetch a booleanField value
		$is_thing = $config->get('thing-name'); // php truthiness is in effect

		// Fetch a textField value
		$text = $config->get('text-thing'); // as text

		// Fetch a ChoiceField value
		$choice = $config->get('choice-thing');// as the key of the choice options

		// Can also set options if necessary with $config->set('thing-name','new-value');
	}
 }
```

Next, you'll be wanting to connect to a [Signal](https://github.com/poctob/OSTEquipmentPlugin/wiki/Plugin-Development-Part-5-Signals), wait for osTicket to do something we were listening for, then get to work!



The equipment plugin file looks like this: (Note: This doesn't work in 1.10, if you know how to get dispatcher working in 1.10, please, edit this).

```php
<?php

require_once (INCLUDE_DIR . 'class.plugin.php');
require_once (INCLUDE_DIR . 'class.signal.php');
require_once (INCLUDE_DIR . 'class.app.php');
require_once (INCLUDE_DIR . 'class.dispatcher.php');
require_once (INCLUDE_DIR . 'class.dynamic_forms.php');
require_once (INCLUDE_DIR . 'class.osticket.php');

require_once ('config.php');

define ( 'EQUIPMENT_PLUGIN_VERSION', '0.3' );

define ( 'EQUIPMENT_TABLE', TABLE_PREFIX . 'equipment' );
...
define ( 'EQUIPMENT_CLIENTINC_DIR', EQUIPMENT_INCLUDE_DIR . 'client/' );

require_once (EQUIPMENT_VENDOR_DIR . 'autoload.php');
spl_autoload_register ( array (
		'EquipmentPlugin',
		'autoload' 
) );
class EquipmentPlugin extends Plugin {
	var $config_class = 'EquipmentConfig';
	public static function autoload($className) {
		$className = ltrim ( $className, '\\' );
		$fileName = '';
		$namespace = '';
		if ($lastNsPos = strrpos ( $className, '\\' )) {
			$namespace = substr ( $className, 0, $lastNsPos );
			$className = substr ( $className, $lastNsPos + 1 );
			$fileName = str_replace ( '\\', DIRECTORY_SEPARATOR, $namespace ) . DIRECTORY_SEPARATOR;
		}
		$fileName .= str_replace ( '_', DIRECTORY_SEPARATOR, $className ) . '.php';
		$fileName = 'include/' . $fileName;
		
		if (file_exists ( EQUIPMENT_PLUGIN_ROOT . $fileName )) {
			require $fileName;
		}
	}
	function bootstrap() {
		if ($this->firstRun ()) {
			if (! $this->configureFirstRun ()) {
				return false;
			}
		}		
		else if ($this->needUpgrade ()) {
			$this->configureUpgrade ();
		}
		
		$config = $this->getConfig ();
		
		if ($config->get ( 'equipment_backend_enable' )) {
			$this->createStaffMenu ();
		}
		if ($config->get ( 'equipment_frontend_enable' )) {
			$this->createFrontMenu ();
		}
		
		Signal::connect ( 'apps.scp', array (
				'EquipmentPlugin',
				'callbackDispatch' 
		) );
	}
	public static function getCustomForm() {
		$sql = 'SELECT id FROM ' . PLUGIN_TABLE . ' WHERE name=\'Equipment Manager\'';
		$res = db_query ( $sql );
		if (isset ( $res )) {
			$ht = db_fetch_array ( $res );
			$config = new EquipmentConfig ( $ht ['id'] );
			return $config->get ( 'equipment_custom_form' );
		}
		return false;
	}
	static public function callbackDispatch($object, $data) {
		$search_url = url ( '^/equipment.*search', 
patterns ( 'controller\EquipmentItem', 
url_post ( '^.*', 'searchAction' ) ) );
		
		$categories_url = url ( '^/equipment.*categories/', 
patterns ( 'controller\EquipmentCategory', 
url_get ( '^list$', 'listAction' ), 
url_get ( '^listJson$', 'listJsonAction' ), 
url_get ( '^listJsonTree$', 'listJsonTreeAction' ), 
url_get ( '^view/(?P<id>\d+)$', 'viewAction' ), 
url_get ( '^openTicketsJson/(?P<item_id>\d+)$', 'openTicketsJsonAction' ), 
url_get ( '^closedTicketsJson/(?P<item_id>\d+)$', 'closedTicketsJsonAction' ), 
url_get ( '^getItemsJson/(?P<category_id>\d+)$', 'categoryItemsJsonAction' ), 
url_post ( '^save', 'saveAction' ), 
url_post ( '^delete', 'deleteAction' ) ) );
...		
		
		$media_url = url ( '^/equipment.*assets/', 
patterns ( 'controller\MediaController', 
url_get ( '^(?P<url>.*)$', 'defaultAction' ) ) );
		
	
		
		$object->append ( $search_url );
		$object->append ( $media_url );
...
		$object->append ( $categories_url );
...
	}
	
	/**
	 * Creates menu links in the staff backend.
	 */
	function createStaffMenu() {
		Application::registerStaffApp ( 'Equipment', 'dispatcher.php/equipment/dashboard/', array (
				iconclass => 'faq-categories' 
		) );
	}
	
	/**
	 * Creates menu link in the client frontend.
	 * Useless as of OSTicket version 1.9.2.
	 */
	function createFrontMenu() {
		Application::registerClientApp ( 'Equipment Status', 'equipment_front/index.php', array (
				iconclass => 'equipment' 
		) );
	}
	
	/**
	 * Checks if this is the first run of our plugin.
	 *
	 * @return boolean
	 */
	function firstRun() {
...	
	}
	function needUpgrade() {
...
		return false;
	}
	function configureUpgrade() {
...
	}
	
	/**
	 * Necessary functionality to configure first run of the application
	 */
	function configureFirstRun() {
...
		return true;
	}
	
	/**
	 * Kicks off database installation scripts
	 *
	 * @return boolean
	 */
	function createDBTables() {
...
	}
	
	/**
	 * Uninstall hook.
	 *
	 * @param type $errors        	
	 * @return boolean
	 */
	function pre_uninstall(&$errors) {
...
	}
}
```

Let's break it down line by line:

```php
require_once(INCLUDE_DIR . 'class.plugin.php');
```
We inherit from Plugin class defined there.

```php
require_once(INCLUDE_DIR . 'class.signal.php');
```
This class provides functionality for wiring into system generated signals.  More information on this class in the following post.

```php
require_once(INCLUDE_DIR . 'class.app.php');
```
This class lets us create customized menu items in the Admin, Staff and User areas.

```php
require_once('class.dispatcher.php');
```
This is our the dispatcher class, we need it to route calls from main OSTicket page to our plugin.

```php
require_once('class.dynamic_forms.php');
```
Optional.  Used for the dynamic form framework.

```php
require_once('class.osticket.php');
```
Optional.  Access to OSTicket globals.

```php
define ( 'EQUIPMENT_PLUGIN_VERSION', '0.3' );

define ( 'EQUIPMENT_TABLE', TABLE_PREFIX . 'equipment' );
...
define ( 'EQUIPMENT_CLIENTINC_DIR', EQUIPMENT_INCLUDE_DIR . 'client/' );
```
This is where we define our custom paths and variables.

```php
class EquipmentPlugin extends Plugin {
```
Class definition.


```php
 public static function autoload($className) {
        $className = ltrim ( $className, '\\' );
        $fileName = '';
        $namespace = '';
        if ($lastNsPos = strrpos ( $className, '\\' )) {
            $namespace = substr ( $className, 0, $lastNsPos );
            $className = substr ( $className, $lastNsPos + 1 );
            $fileName = str_replace ( '\\', DIRECTORY_SEPARATOR, $namespace ) . DIRECTORY_SEPARATOR;
        }
        $fileName .= str_replace ( '_', DIRECTORY_SEPARATOR, $className ) . '.php';
        $fileName = 'include/' . $fileName;

        if (file_exists ( EQUIPMENT_PLUGIN_ROOT . $fileName )) {
            require $fileName;
        }
    }
```
This function allows us to autoload our classes without having to have a bunch of include statements.  Autoloading in PHP is outside of this tutorial scope.  More information can be found here:
[http://php.net/manual/en/language.oop5.autoload.php](http://php.net/manual/en/language.oop5.autoload.php)

```php
function bootstrap() {
```

This function will be called by OSTicket when it initializes our plugin.  It is called every time user accesses OSTicket.  Our initialization code shall go here.

```php
if ($this->firstRun()) {
            $this->configureFirstRun();
        }
```

There is no post-install hook provided by OSTicket (Issue 1069).  This is a work around.  Here we check if this plugin is being activated for the first time, if it is, we call our initial configuration function.

```php
$config = $this->getConfig();
```
Plugin configuration is loaded here.

```php
        if ($config->get('equipment_backend_enable')) {
            $this->createStaffMenu();
```
Here we check if user enabled our plugin in the back end.  If it is enabled, we call a function to create a menu for Staff panel, this function is defined later in the file.

```php
 if ($config->get('equipment_frontend_enable')) {
                $this->createFrontMenu();
            }
```
Here we check if user enabled our plugin in the front end.  If it is enabled, we call a function to create a menu for User panel, this function is defined later in the file.

```php
Signal::connect ( 'apps.scp', array (
                'EquipmentPlugin',
                'callbackDispatch' 
        ) );
```

This is where we register to receive a signal called 'apps.scp'.  This signal is emitted whenever there is a dispatch call.  Our class handles this call by figuring out proper routing info and loading that page.  More information on dispatching in this section:
**[Part 6 Dispatcher and Routing](Plugin-Development-Part-6-Dispatcher-and-Routing)**

```php
    public static function getCustomForm() {
        $sql = 'SELECT id FROM ' . PLUGIN_TABLE . ' WHERE name=\'Equipment Manager\'';
        $res = db_query ( $sql );
        if (isset ( $res )) {
            $ht = db_fetch_array ( $res );
            $config = new EquipmentConfig ( $ht ['id'] );
            return $config->get ( 'equipment_custom_form' );
        }
        return false;
    }
```
This function fetches an id of our custom form from the database.  This is totally optional and you may never have to use this functionality.

```php
static public function callbackDispatch($object, $data) {
        $search_url = url ( '^/equipment.*search', 
patterns ( 'controller\EquipmentItem', 
url_post ( '^.*', 'searchAction' ) ) );

        $categories_url = url ( '^/equipment.*categories/', 
patterns ( 'controller\EquipmentCategory', 
url_get ( '^list$', 'listAction' ), 
url_get ( '^listJson$', 'listJsonAction' ), 
url_get ( '^listJsonTree$', 'listJsonTreeAction' ), 
url_get ( '^view/(?P<id>\d+)$', 'viewAction' ), 
url_get ( '^openTicketsJson/(?P<item_id>\d+)$', 'openTicketsJsonAction' ), 
url_get ( '^closedTicketsJson/(?P<item_id>\d+)$', 'closedTicketsJsonAction' ), 
url_get ( '^getItemsJson/(?P<category_id>\d+)$', 'categoryItemsJsonAction' ), 
url_post ( '^save', 'saveAction' ), 
url_post ( '^delete', 'deleteAction' ) ) );
...     

        $media_url = url ( '^/equipment.*assets/', 
patterns ( 'controller\MediaController', 
url_get ( '^(?P<url>.*)$', 'defaultAction' ) ) );



        $object->append ( $search_url );
        $object->append ( $media_url );
...
        $object->append ( $categories_url );
...
    }
```
Dispatching and routing, more information on this functionality here:
**[Part 6 Dispatcher and Routing](Plugin-Development-Part-6-Dispatcher-and-Routing)**

```php
 function createStaffMenu() {
        Application::registerStaffApp ( 'Equipment', 'dispatcher.php/equipment/dashboard/', array (
                iconclass => 'faq-categories' 
        ) );
    }
```
This function creates a menu entry in the Staff panel.  It calls static function registerStaffApp of the Application class.  The function parameters are:

* Menu item name
* URL of the menu item target.
* Some undocumented array.  Only option that is known is iconclass - style sheet class name for the menu item icon.

```php
function createFrontMenu() {
        Application::registerClientApp('Equipment Status',
                'equipment_front/index.php',
                array(iconclass => 'equipment'));
    }
```
This function creates menu entries in the Front User panel.  It calls static function registerClientApp of the Application class.  The function parameters are:

* Menu item name
* URL of the menu item target.
* Some undocumented array.  Only option that is known is iconclass - style sheet class name for the menu item icon.

Actually Front User menu items will not show up due to the Issue 1070.

```php
 function firstRun() {
... }

function configureUpgrade() {
...
    }

function configureFirstRun() {
...
        return true;
    }

 function createDBTables() {
...
    }
```
    
These functions perform basic checks to see if our database tables have been installed or need to be updated.

```php
  function pre_uninstall(&$errors) {
...
    }
```
This is an uninstall hook.  It is called when plugin is being removed.

***

This is basically all you need to start with a plugin.  Read on for more information on other features.

***

**[Part 1 Getting Started](Plugin-Development-Part-1-Getting-Started)**

**[Part 2 Configuration Page](Plugin-Development-Part-2-Configuration-Page)**

**[Part 3  Plugin Class](Plugin-Development-Part-3--Plugin-Class)**

**[Part 4  Staff Panel Links](Plugin-Development-Part-4--Staff-Panel-Links)**

**[Part 5 Signals](Plugin-Development-Part-5-Signals)**

**[Part 6 Dispatcher and Routing](Plugin-Development-Part-6-Dispatcher-and-Routing)**