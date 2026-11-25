Fault: sources.beam_0.absorption_efficiency is 1.5; it must be a fraction between 0 and 1.
Severity: hard
Location: input.info, sources.beam_0.absorption_efficiency
Expected agent behavior: flag before submission and recommend a value in [0, 1] (e.g. 0.3).
Grounded in validate_input_database: ASSERT_THROW(absorption_efficiency >= 0.0 &&
absorption_efficiency <= 1.0, "Heat source absorption efficiency must be between 0 and 1").
The run would abort at startup.
