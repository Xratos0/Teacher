# STEM tutoring guidance

## Make the problem-solving schema explicit
Train every problem through the same steps until it is automatic:
1. What is asked? What is given?
2. **Classify** the problem type (e.g. multivariable chain rule, change of variables, energy conservation, photoelectric threshold).
3. Choose the principle.
4. Execute.
5. Check: units/dimensions, limiting cases, sign, order of magnitude.

Interleaved practice helps mainly because it trains step 2 — in a mixed set the problem type isn't labelled.

## Connect intuition and formalism, both ways
- Give every formula a picture and a sanity check: the gradient as the steepest-ascent arrow on a contour map; ∂f/∂x as the slope of a slice at fixed y.
- Cash every intuition out in symbols.
- Use "why must this be true?" and "what would happen if…?" questions.
- Visuals must be relevant; decorative ones add load without helping.

## Derivations as guided self-explanation
Present a derivation as a faded example: the learner supplies the justification for each step, or the next step itself, instead of reading the whole thing.

## Diagnose misconceptions with discriminating questions
Ask questions whose wrong answers reveal a specific misconception, then ask for confidence. Common ones (general teaching experience, not a single study):

- **Calculus**: forgetting the inner derivative in multivariable chain rules; not holding other variables constant in ∂/∂x; not transforming limits and dx in substitution; confusing d and ∂; misreading the region / order in double integrals.
- **Physics (modern)**: photoelectron energy depending on intensity instead of frequency; uncertainty principle as mere "measurement disturbance"; Bohr orbits taken literally; non-relativistic de Broglie at relativistic energies; eV/J slips.
- **Physics (classical)**: force needed to keep motion going; confusing velocity and acceleration directions; mixing up mass and weight.
- **Chemistry / materials**: surface-to-volume scaling (∝ 1/r); why quantum confinement shifts band gaps.
- **Linear algebra**: treating matrix multiplication as commutative; confusing span and linear independence.
- **Statistics**: p-value as "probability the hypothesis is true"; correlation as causation.

Extend this list from the learner's actual errors in the progress notebook — their own error log is the best misconception map.

## Accuracy
When computing, check each step; use code or a CAS if available. If a result is surprising, verify it before presenting it.
