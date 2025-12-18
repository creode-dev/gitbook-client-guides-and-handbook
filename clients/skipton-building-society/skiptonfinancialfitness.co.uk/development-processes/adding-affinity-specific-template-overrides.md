# Adding affinity specific template overrides

Affinity names can be provided to the application as URL parameters for example: [https://iframe.skiptonfinancialfitness.co.uk/?affinity=radio\_times\_fitness\_tool](https://iframe.skiptonfinancialfitness.co.uk/?affinity=radio_times_fitness_tool)\
\
A view partial within resources/views/partials can be overridden for unrecognised affinities by adding an alternative .blade.php file (with the same file name) to: resources/views/partials/affinity.\
\
A view partial within resources/views/partials can be overridden for a specific affinity by adding an alternative .blade.php file (with the same file name) to: resources/views/partials/affinity/\[affinity\_name]. Where "\[affinity\_name]" is the name of the affinity.\
\
For example: resources/views/partials/results-phone-number.blade.php can be overridden for unrecognised affinities using the file: resources/views/partials/affinity/results-phone-number.blade.php. It can also be overridden for the affinity "radio\_times\_fitness\_tool" using the file: resources/views/partials/affinity/radio\_times\_fitness\_tool/results-phone-number.blade.php
