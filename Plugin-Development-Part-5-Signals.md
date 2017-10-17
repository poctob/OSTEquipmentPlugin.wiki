### Part 5.  Signals

OSTicket provides a signal routing class that will allow you to subscribe to or to emit a signal. 

This class is defined in [INSTALL_ROOT]/include/class.signal.php. It's fairly simple, a static function `connect` can be called to subscribe to a signal, static function `send` can be used to generate a signal.  A quick grep on the directory show where it emits these signals:
(updated for 1.10)
```bash
ajax.php:Signal::send('ajax.client', $dispatcher);
api/http.php:Signal::send('api', $dispatcher);
apps/dispatcher.php:Signal::send('ajax.client', $dispatcher);
include/class.message.php:        Signal::connect('session.close', function($null, $info) use ($self) {
include/class.ticket.php:        Signal::send('model.updated', $this);
include/class.ticket.php:        Signal::send('ticket.create.before', null, $vars);
include/class.ticket.php:        Signal::send('ticket.create.validated', null, $vars);
include/class.ticket.php:        Signal::send('ticket.created', $ticket);
include/class.mailparse.php:        Signal::send('mail.received', $this, $info);
include/class.mailparse.php:        Signal::send('mail.decoded', $decoder, $info);
include/class.staff.php:        Signal::send('auth.pwreset.email', $this, $info);
include/class.osticket.php:        Signal::send('syslog', null, $info);
include/class.dynamic_forms.php:Signal::connect('model.created',
include/class.dynamic_forms.php:Signal::connect('model.updated',
include/class.dynamic_forms.php:Signal::connect('model.created',
include/class.dynamic_forms.php:Signal::connect('model.deleted',
include/class.dynamic_forms.php:Signal::connect('model.updated',
include/class.client.php:            Signal::send('auth.pwchange', $this->getUser(), $info);
include/class.cron.php:        Signal::send('cron', null, $data);
include/class.auth.php:    // Signal method to allow performing extra things when a user is logged
include/class.auth.php:    // Signal method to allow performing extra things when a user is logged
include/class.auth.php:        Signal::send('auth.login.failed', null, $info);
include/class.auth.php:            Signal::send('auth.pwchange', $user, $info);
include/class.auth.php:        Signal::send('auth.login.succeeded', $staff);
include/class.auth.php:        Signal::send('auth.logout', $staff);
include/class.auth.php:Signal::connect('api', function($dispatcher) {
include/class.auth.php:        Signal::send('auth.pwreset.login', $staff);
include/class.auth.php:        Signal::send('auth.pwreset.login', $client);
include/class.task.php:        Signal::send('model.updated', $this);
include/class.task.php:        Signal::send('task.created', $task);
include/class.export.php:        Signal::send('export.tables', $this, $this->tables);
include/class.organization.php:        Signal::send('organization.created', $org);
include/class.thread.php:        Signal::send('threadentry.created', $entry);
include/class.search.php:        Signal::connect('threadentry.created', array($this, 'createModel'));
include/class.search.php:        Signal::connect('ticket.created', array($this, 'createModel'));
include/class.search.php:        Signal::connect('user.created', array($this, 'createModel'));
include/class.search.php:        Signal::connect('organization.created', array($this, 'createModel'));
include/class.search.php:        Signal::connect('model.created', array($this, 'createModel'), 'FAQ');
include/class.search.php:        Signal::connect('model.updated', array($this, 'updateModel'));
include/class.search.php:        Signal::connect('model.deleted', array($this, 'deleteModel'));
include/class.search.php:            Signal::connect('cron', array($this, 'IndexOldStuff'));
include/class.search.php:Signal::connect('system.install',
include/class.signal.php: * Signals implement a simple publish/subscribe event model. To keep things
include/class.signal.php: * that for every given Signal::connect() function call, somewhere else in
include/class.signal.php: * the codebase there exists a Signal::send() for the same named signal.
include/class.signal.php:class Signal {
include/class.signal.php:     * Signal::connect('user.auth', 'function');
include/class.signal.php:     * Signal::send('user.login', $this, array('username'=>'blah'));
include/class.mailfetch.php:        Signal::send('mail.decoded', $this, $info);
include/class.mailfetch.php:        Signal::send('mail.processed', $this, $vars);
include/class.orm.php:            Signal::send('model.deleted', $this);
include/class.orm.php:            Signal::send('model.created', $this);
include/class.orm.php:            Signal::send('model.updated', $this, $data);
include/class.ostsession.php:        Signal::send('session.close', null, $i);
include/class.i18n.php:        Signal::send('config.ttfonts', null, $rv);
include/class.user.php:            Signal::send('user.created', $user);
include/class.user.php:        Signal::send('auth.pwreset.email', $this->getUser(), $info);
scp/apps/dispatcher.php:    Signal::send('apps.admin', $dispatcher);
scp/apps/dispatcher.php:    Signal::send('apps.scp', $dispatcher);
scp/autocron.php:Signal::send('cron', null, $data);
scp/ajax.php:Signal::send('ajax.scp', $dispatcher);
setup/test/tests/test.signals.php:class SignalsTest extends Test {
setup/test/tests/test.signals.php:    var $name = "Signals checks";
setup/test/tests/test.signals.php:    function testFindSignalPublisher() {
setup/test/tests/test.signals.php:            if (preg_match_all("/^ *Signal::send\('([^']+)'/m",
setup/test/tests/test.signals.php:            if (preg_match_all("/^ *Signal::connect\('([^']+)'/m",
setup/test/tests/test.signals.php:                            "Signal '{$match[0]}' is never sent");
setup/test/tests/test.signals.php:return 'SignalsTest';
setup/inc/class.installer.php:        Signal::send('system.install', $this);
setup/doc/signals.md:osTicket Signals API
setup/doc/signals.md:for every given Signal::connect() function call, somewhere else in the
setup/doc/signals.md:codebase there exists a Signal::send() for the same-named signal.
setup/doc/signals.md:    Signal::send('signal.name', $this, $info);
setup/doc/signals.md:    Signal::connect('signal.name', 'function', optional 'check_callable');
setup/doc/signals.md:Signals in osTicket
```
You may find some of these useful for your plugin. Another option would be to add some database triggers that will update your data tables in reaction to some event generated by the OSTicket core system.

If you want to know more about signals, read the documentation provided in [/setup/doc/signals.md](https://github.com/osTicket/osTicket/blob/develop/setup/doc/signals.md)

The important part to note, is the Signal::connect('signal.name', XXX) the XXX is a `callable` function!, which takes the extra send parameters as it's parameters, ie: 
`Signal::send('ticket.created',$this);` ==> get's received by ==> `Signal::connect('ticket.created',function(Ticket $ticket){ // do something with the ticket!});`

***

**[Part 1 Getting Started](Plugin-Development-Part-1-Getting-Started)**

**[Part 2 Configuration Page](Plugin-Development-Part-2-Configuration-Page)**

**[Part 3  Plugin Class](Plugin-Development-Part-3--Plugin-Class)**

**[Part 4  Staff Panel Links](Plugin-Development-Part-4--Staff-Panel-Links)**

**[Part 5 Signals](Plugin-Development-Part-5-Signals)**

**[Part 6 Dispatcher and Routing](Plugin-Development-Part-6-Dispatcher-and-Routing)**