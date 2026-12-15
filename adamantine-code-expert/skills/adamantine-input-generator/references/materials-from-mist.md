# Using MIST for Adamantine 1.1 material data

Use the MIST Python library (`mistlib`) to obtain material values. Do not read or transcribe the
MIST JSON records by hand. MIST is still a data source, not a converter to the Adamantine 1.1 JSON
deck: its Adamantine writer emits the older Boost `.info` layout, so the agent takes MIST's
evaluated values and places them into the 1.1 `materials.material_<id>` JSON subtree itself.

## Workflow

1. **Install and load.** `pip install` from <https://github.com/ORNL-MDF/mist> (the `mistlib`
   package; `pandoc` is needed only for markdown/PDF output). Records live in the repository's
   `material_data/` directory (formerly `examples/`). Available records include `SS316L`, `AlCu`,
   `17-4PH`, `IN625`, `IN718`, and `nickel_aluminum_bronze`. Load one with
   `mistlib.core.MaterialInformation("<path>/material_data/<name>.json")`. If the requested
   alloy has no record, ask the user; do not substitute another source.
2. **Get values through MIST.** Use `mat.get_property(name, "adamantine", T)` for scalar or
   Laurent-polynomial properties, and `mat.properties[name]` for `.value`, `.unit`, `.reference`,
   `.uncertainty`, and `.dependent_variable_unit`. Alternatively call
   `mat.write_adamantine_input(<scratch file>)` and read the values it produces. Treat that file as
   an intermediate; never ship it as the deck.
3. **Mind the evaluation temperature.** `write_adamantine_input` evaluates every
   temperature-dependent property at the **solidus** temperature. Report that, and ask the user if
   a different reference temperature is wanted. `get_property` passes the temperature straight to
   the polynomial, so check `dependent_variable_unit`: some records (for example IN625 and IN718
   solid conductivity) are polynomials in **°C**, so pass the temperature in °C, not K. Never
   evaluate a polynomial outside the range its reference supports.
4. **Map like-for-like only.**
   - `specific_heat_solid`/`_liquid` → `specific_heat` of the solid/liquid state
   - `thermal_conductivity_solid`/`_liquid` → `thermal_conductivity_x/_y/_z` of that state
     (MIST's writer now sets x, y and z equal, so isotropy is an assumption: state it)
   - `density` → `density` (MIST has one value; it is written to both states, and it does not
     establish powder density)
   - `solidus_eutectic_temperature` → `solidus`; `liquidus_temperature` → `liquidus`
   - `latent_heat_fusion` → `latent_heat`
   - `emissivity` → emissivity only when the record has it (17-4PH and nickel aluminum bronze do
     not; MIST warns on stderr and omits it). Ask rather than guess.
   - Do not map `laser_absorption` to `absorption_efficiency` without the user confirming the
     definition and calibration for the beam.
   - Fields with no Adamantine 1.1 counterpart (viscosity, Marangoni coefficient, vaporization
     data, molecular mass, thermal expansion) are not copied unless the case needs them and the
     meaning matches. `thermal_expansion` is a candidate for a mechanical case; confirm it.
5. **Do not copy one state into another.** MIST records usually have no powder properties, no
   Lamé/plastic parameters, no convection coefficients and no ambient temperatures. Leave those
   unresolved and ask the user.
6. **Check units.** MIST gives SI-style units (`J/(kg~K)`, `J/(m~s~K)`, `kg/m^3`, `K`). Confirm
   they match the deck's units before writing and never convert silently.
7. **Property format.** The MIST writer targets `property_format polynomial`. If a temperature
   dependence cannot be represented exactly (for example the user wants `table`, or the record is
   a Laurent polynomial and a single evaluated value would discard the dependence), ask for an
   approved temperature interval and resolution or a project-approved conversion. Do not truncate
   a polynomial or invent a table. Say plainly when scalar values are the evaluation of a
   temperature-dependent record at a single temperature.
8. **Provenance.** In the response, record for each value the MIST record name, field name, unit,
   reference, uncertainty, evaluation temperature, and the record's `note`. Many references are
   `"None"`; say so.

## Notes on specific records

- Several records state in their `note` that liquid values are copied from solid values or are
  scalar simplifications (17-4PH, nickel aluminum bronze), or borrowed from another alloy
  (IN718 viscosity/Marangoni from IN625; vaporization data from pure nickel). Pass these notes on.
- The Adamantine Utils input validator does not check material-property table or polynomial
  contents, so passing structural validation says nothing about the conversion.

## Sources

- MIST repository and usage: <https://github.com/ORNL-MDF/mist>
- Material records: <https://github.com/ORNL-MDF/mist/tree/main/material_data>
- MIST material model and writers: <https://github.com/ORNL-MDF/mist/blob/main/mistlib/core.py>
- Adamantine Utils JSON validator: <https://github.com/adamantine-sim/adamantine-utils/tree/main/adamantine_utils/validate_input_database>
