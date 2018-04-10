These are changes that currently can't be implemented without breaking functionality in the systems of some users, therefore these will be changes that will be incorporated into the next major version, 6.0. This version will not be able to be upgraded to from a previous version and any databases pre-6.0 will not be able to be imported.

## Breaking changes (requires major version change)

- [X] Add unique_id entries to remaining SQL tables of controllers (lcd, lcd_data, conditional, conditional_data, graph (dashboard), method, method_data, role, timer, user, etc.).
- [X] Change controllers (e.g. PID) to using unique_id rather than id.
- [X] Make conditional action "activate/deactivate [controller]" more generic, with list of all available controllers that can be manipulated (i.e. store only unique_id and the conditional controller will find the controller to affect).
- [X] Change method table relay_id from Integer to Text (and change page loop to choices_output and ID).
- [X] Remove multiplexer integration (this should be handled by the Linux kernel).
- [X] Rename SQL tables (sensor->input, relay->output, graph->dashboard, etc.).
- [X] Allow the user to enable the display of lowering PID outputs as negative values on graphs.
- [ ] Use actual values for Solid Gauge stops ([#434](https://github.com/kizniche/mycodo/issues/434)).