**Make sure that you have downloaded correct version matching your OSTicket installation from here https://github.com/poctob/OSTEquipmentPlugin/releases**

1. Installation
*  Unzip the archive into your OSTicket installation directory.
*  Make sure that the the following directories have read permissions enabled for your web server user:
 `<OSTicket Install Root>/include/upgrader/equipment`
`<OSticket Install Root>/equipment`
*  Login into the backend admin panel.  You should have Equipment tab.
*  Click Equipment tab.  Enter your database tables prefix, don't forget the underscore.  Click install.
*  Once complete, you will need to enable equipment in the admin panel and also allow groups (including admins) to manage equipment.
*  Go to staff panel and explore equipment tab. You will need to add equipment category and status before you can add equipment item.