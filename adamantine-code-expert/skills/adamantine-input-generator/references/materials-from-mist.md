# Using MIST material records for Adamantine 1.1

Use MIST as the preferred source for material values, but treat it as a data source rather than an
automatic Adamantine deck converter. MIST records describe values, units, temperature dependence,
references, and uncertainty. The agent must preserve that provenance when mapping data into an
Adamantine `materials.material_<id>` subtree.

## Workflow

1. Identify the exact MIST record and material name. Record the MIST file or record URL, field
   names, references, units, uncertainty, and temperature conditions in the response.
2. Map only like-for-like properties. For example, `specific_heat_solid` maps to the solid-state
   `specific_heat`; `liquidus_temperature` maps to `liquidus`; and `latent_heat_fusion` maps to
   `latent_heat` when the MIST source and requested model use those definitions.
   Do not automatically map MIST `laser_absorption` to Adamantine `absorption_efficiency`; confirm
   that the definitions and process calibration match the requested beam.
3. Do not copy one state into another. A solid density entry does not establish powder or liquid
   density. MIST records that omit a required Adamantine 1.1 field leave that field unresolved.
4. Check units and temperature dependence before writing values. Do not silently change units,
   extrapolate beyond the source's stated range, or discard uncertainty and citations.
5. If a temperature-dependent MIST value cannot be represented exactly in the Adamantine 1.1
   property format, ask the user for an approved temperature interval and table resolution or a
   project-approved conversion. Do not truncate a Laurent polynomial into a lower-order polynomial
   or invent a table.
6. MIST conductivity may be scalar while Adamantine requires x/y/z components. Use the same value
   for all axes only when the record or user specifies isotropic conductivity; otherwise ask.
7. A MIST record does not establish Adamantine-specific mechanical parameters, powder properties,
   convection coefficients, or boundary ambient temperatures unless those fields are explicitly
   present and their meanings match.

## Example record

The MIST repository includes `examples/SS316L.json`. It provides, among other data, a density
reported at 298 K, solid and liquid specific heat, solid and liquid thermal conductivity,
solidus/liquidus temperatures, latent heat of fusion, emissivity, and laser absorption. The example
does not provide a powder-state property set or the Lamé/plastic parameters required for a
thermo-mechanical case. Its scalar density and conductivity values are not automatically valid for
every phase or anisotropic component.

MIST represents some temperature-dependent values as `value_laurent_poly` pairs of coefficient and
exponent. The MIST library can evaluate such a function at a requested temperature, but the
Adamantine Utils input validator explicitly does not check material-property table or polynomial
contents. Successful structural validation therefore does not validate a conversion or its
physical adequacy.

## Sources

- MIST repository and usage: <https://github.com/ORNL-MDF/mist>
- Example SS316L record: <https://github.com/ORNL-MDF/mist/blob/main/examples/SS316L.json>
- MIST material model implementation: <https://github.com/ORNL-MDF/mist/blob/main/mistlib/core.py>
- Adamantine Utils JSON validator: <https://github.com/adamantine-sim/adamantine-utils/tree/main/adamantine_utils/validate_input_database>
