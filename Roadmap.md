# Roadmap

An overview of what the core ChemKED development team is planning to work on over the next few months.

This is a living document, and will evolve as our priorities shift and grow. This outlines our major priorities, but is more a general guideline of where we plan to go rather than a strict timeline.

Feel free to file issues or pull requests if you have any questions, concerns, or suggestions.

## ChemKED file format

### v0.1:

This version represents the final version of the ChemKED database format for ignition delay experiments.

 * Define `species` object with either identifier (e.g., InChI) or elemental makeup: issue #8

### v1.0

 * Support for laminar flame experiments
 * Support for flow reactor experiments

## PyKED package

### v0.1:

 * rename package to PyKED to avoid confusion with ChemKED file format: issue #15
 * Check for extra authors in `reference` field: issue #11
 * More stringent author name validation with DOI: issue #12
 * pandas DataFrame output
 * Add support for version comparisons with database formats

### v1.0

 * support for DataCite DOIs: issue #9
 * Support for laminar flame experiments
 * Support for flow reactor experiments
