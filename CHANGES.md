moodle-tool_updatecheck
=======================

Changes
-------

### Unreleased

* 2026-12-29 - Deprecation: Remove support for $CFG->admin as it has been deprecated in Moodle core.

### v5.3-r2

* 2026-10-27 - Show a notice on the report page and on the settings page if Moodle core is configured not to check for available updates automatically, as this plugin contacts the Moodle update server nevertheless, and document the data which is sent to the Moodle update server in the README.

### v5.3-r1

* 2026-10-23 - Tests: Run the Behat scenarios which check the system status page with JavaScript, as Moodle core streams the check results into this page since Moodle 5.3 (MDL-79127).
* 2026-10-05 - Prepare compatibility for Moodle 5.3.

### v5.2-r2

* 2026-09-23 - Add setting to reduce the details of the checks API / CLI output regarding the list of available updates.
* 2026-09-23 - Add a CLI script which outputs the details of the checks on all Moodle versions and on multiple lines, with its own settings section "Checks CLI".
* 2026-09-18 - Remove BS4 styles.

### v5.2-r1

* 2026-09-18 - Prepare compatibility for Moodle 5.2.

### v5.1-r1

* 2026-09-18 - Prepare compatibility for Moodle 5.1.

### v5.0-r1

* 2026-09-18 - Prepare compatibility for Moodle 5.0.

### v4.5-r1

* 2026-09-18 - Initial version.
