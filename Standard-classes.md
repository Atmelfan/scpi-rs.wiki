# Standard classes
The

# Organisation
Modules within braces `[]` indicates that it is an extended (i.e. optional) functionality.
* `scpi_instrument`
	* `::class` - Standard instrument classes
		* `::meter` - The Digital meter class. Keyword is a compound of the meter functions (example: `DCVOLTMETER|ACVOLTMETER|OHMMETER`).
			* `::meter_fn`
				* [ ] `::dcvoltmeter`
				* [ ] `::acvoltmeter`
				* [ ] `::dcammeter`
				* [ ] `::acammeter`
				* [ ] `::ohmmeter`
				* [ ] `::fohmmeter`
			* [ ] `[::etrigger]`
			* [ ] `[::terminals]`
			* [ ] `[::ocompensated]`
		* `::dcpsupply` - The DC power supply class. Keyword is `DCPSUPPLY`.
			* [ ] `[::measure]`
			* [ ] `[::multiple]`
			* [ ] `[::trigger]`
		* `::rfsource` - The RF source class. Keyword is `RFSOURCE`.
			* [ ] `[::am]`
			* [ ] `[::fm]`
			* [ ] `[::pulm]`
			* [ ] `[::fasweep]`
			* [ ] `[::fssweep]`
			* [ ] `[::pasweep]`
			* [ ] `[::pssweep]`
			* [ ] `[::flist]`
			* [ ] `[::marker]`
			* [ ] `[::trigger]`
			* [ ] `[::reference]`