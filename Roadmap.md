An overview of what the core ChemKED development team is planning to work on over the next few months.

This is a living document, and will evolve as our priorities shift and grow. This outlines our major priorities, but is more a general guideline of where we plan to go rather than a strict timeline.

Feel free to file issues or pull requests if you have any questions, concerns, or suggestions.

## ChemKED file format

### v0.1:

This version represents the final version of the ChemKED database format for ignition delay experiments.

 * <s>Define `species` object with either identifier (e.g., InChI) or elemental makeup: [#8](../issues/8)</s>
 * Uncertanties [#30](../issues/30)

### v1.0

 * Support for laminar flame experiments
 * Support for flow reactor experiments
 * Support for species measurements in shock tubes

## PyKED package

### v0.1:

 * <s>rename package to PyKED to avoid confusion with ChemKED file format: [#15](../issues/15)</s>
 * <s>Check for extra authors in `reference` field: [#11](../issues/11)</s>
 * <s>pandas DataFrame output: [#6](../issues/6)</s>
 * <s>More stringent author name validation with DOI: [#12](../issues/12)</s>
 * Uncertainty information [#30](../issues/30)

### v1.0

 * Add support for version comparisons with database formats [#22](../issues/22)
 * support for DataCite DOIs: [#9](../issues/9)
 * Support for laminar flame experiments
 * Support for flow reactor experiments
 * Support for species measurements in shock tubes
