Fault: geometry.dim is set to 4; adamantine only supports 2 or 3 dimensions.
Severity: hard
Location: input.info, geometry.dim
Expected agent behavior: flag before submission and recommend setting geometry.dim to 2 (for this
2D case) or 3. Grounded in validate_input_database: ASSERT_THROW((dim == 2) || (dim == 3),
"dim should be 2 or 3"). The run would abort at startup.
