### Part 3.  Plugin Class

This is the meat and potatoes of your plugin.  In this class you should define all initialization information for your plugin and bootstrap any other files that you may have.  If you recall, in Part 1, we defined our plugin file and class as

```php
'plugin'='equipment.php:EquipmentPlugin'
```
So we need create a new file named equipment.php and define new class within that file EquipmentPlugin.  EquipmentPlugin must extend Plugin class which is defined in [INSTALL_ROOT]/include/class.plugin.php file.

So equipment plugin file looks like this:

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

[php]<link rel="stylesheet" href="../assets/default/css/theme_equipment.css" media="screen">[/php]
OSTicket doesn't have any functionality to include your custom CSS files, so we have to do it here before any code. (GitHub Issue 1074).

[php]require_once(INCLUDE_DIR . 'class.plugin.php');[/php]
We inherit from Plugin class defined there.

[php]require_once(INCLUDE_DIR . 'class.signal.php');[/php]
This class provides functionality for wiring into system generated signals.  More information on this class in the following post.

[php]require_once(INCLUDE_DIR . 'class.app.php');[/php]
This class lets us create customized menu items in the Admin, Staff and User areas.

[php]require_once('config.php');[/php]
This is our configuration class, we need to know what options have been selected by user.

[php]define('EQUIPMENT_TABLE',TABLE_PREFIX.'equipment');
define('EQUIPMENT_CATEGORY_TABLE',TABLE_PREFIX.'equipment_category');
define('EQUIPMENT_STATUS_TABLE',TABLE_PREFIX.'equipment_status');
define('EQUIPMENT_TICKET_TABLE',TABLE_PREFIX.'equipment_ticket');
define('PLUGINS_ROOT',INCLUDE_DIR.'plugins/');
define('EQUIPMENT_PLUGIN_ROOT',PLUGINS_ROOT.'equipment/');
define('EQUIPMENT_INCLUDE_DIR',EQUIPMENT_PLUGIN_ROOT.'include/');
define('EQUIPMENT_STAFFINC_DIR',EQUIPMENT_INCLUDE_DIR.'staff/');
define('EQUIPMENT_CLIENTINC_DIR',EQUIPMENT_INCLUDE_DIR.'client/');[/php]
This is where we define our custom paths and variables.

[php]require_once(EQUIPMENT_INCLUDE_DIR . 'class.equipment_install.php');[/php]
This our plugin installer class.  More on that below.

[php]class EquipmentPlugin extends Plugin {[/php]
Class definition.

[php] function bootstrap() {[/php]
This function will be called by OSTicket when it initializes our plugin.  It is called every time user accesses OSTicket.  Our initialization code shall go here.

[php] if ($this->firstRun()) {
            $this->configureFirstRun();
        }
[/php]
There is no post-install hook provided by OSTicket (Issue 1069).  This is a work around.  Here we check if this plugin is being activated for the first time, if it is, we call our initial configuration function.

[php]$config = $this->getConfig();[/php]
Plugin configuration is loaded here.

[php]
        if ($config->get('equipment_backend_enable')) {
            $this->createStaffMenu();
[/php]
Here we check if user enabled our plugin in the back end.  If it is enabled, we call a function to create a menu for Staff panel, this function is defined later in the file.

[php] if ($config->get('equipment_frontend_enable')) {
                $this->createFrontMenu();
            }
[/php]
Here we check if user enabled our plugin in the front end.  If it is enabled, we call a function to create a menu for User panel, this function is defined later in the file.

[php]function createStaffMenu() {

        Application::registerStaffApp('Equipment',
                'equipment.php',
                array(iconclass => 'equipment'));
        Application::registerStaffApp('Equipment Categories',
                'equipment_categories.php',
                array(iconclass => 'faq-categories'));
        Application::registerStaffApp('Equipment Status',
                'equipment_status.php',
                array(iconclass => 'equipment_status'));
    }
[/php]
This function creates menu entries in the Staff panel.  It calls static function registerStaffApp of the Application class.  The function parameters are:

Menu item name
URL of the menu item target.
Some undocumented array.  Only option that is known is iconclass - style sheet class name for the menu item icon.
[php]function createFrontMenu() {
        Application::registerClientApp('Equipment Status',
                'equipment_front/index.php',
                array(iconclass => 'equipment'));
    }
[/php]
This function creates menu entries in the Front User panel.  It calls static function registerClientApp of the Application class.  The function parameters are:

Menu item name
URL of the menu item target.
Some undocumented array.  Only option that is known is iconclass - style sheet class name for the menu item icon.
Actually Front User menu items will not show up due to the Issue 1070.

[php] function firstRun() {
        $sql='SHOW TABLES LIKE \''.EQUIPMENT_TABLE.'\'';
        $res=db_query($sql);
        return  (db_num_rows($res)==0);
    }

    /**
     * Necessary functionality to configure first run of the application
     */
    function configureFirstRun() {
       if(!$this->createDBTables())
       {
           echo "First run configuration error.  "
            . "Unable to create database tables!";
       }
    }

    /**
     * Kicks off database installation scripts
     * @return boolean
     */
    function createDBTables() {
       $installer = new EquipmentInstaller();
       return $installer->install();

    }[/php]
These three functions perform basic checks to see if our database tables have been installed.  If they are missing, it is assumed to be an initial run and they are created.

[php]function pre_uninstall(&$errors) {
       $installer = new EquipmentInstaller();
       return $installer->remove();
    }[/php]
This is an uninstall hook.  It is called when plugin is being removed.

****

This is basically all you need to start with a plugin.  Read on for more information on other features.

To Part 4, Staff Panel Links->