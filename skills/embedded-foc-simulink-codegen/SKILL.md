---
name: embedded-foc-simulink-codegen
description: Build, revise, simulate, test, and prepare PMSM/BLDC field-oriented-control Simulink models for deterministic embedded C code generation on MCU or DSP targets. Use for Clarke/Park transforms, dq current and speed loops, SVPWM, I-F startup and handoff, Hall/encoder/resolver feedback, Luenberger/SMO/EKF/nonlinear-flux observers, multirate execution, synchronized PWM/current acquisition, analog front ends, independent hardware trips, telemetry/calibration, vendor motor-control SDK migration, ERT, or generated-code deployment. Pair with simulink-model-auditor for generic and FOC-specific audits.
---

# Embedded FOC Simulink Codegen

Use these constraints to guide FOC design decisions, preserve the requested scope, and document verification. Inspect and change the actual model with MathWorks tools. Use `simulink-model-auditor` for independent checks and the build helper for authorized code generation.

## Route every model operation through official tools

Read `references/official-execution-routing.md` before touching a model.

1. Inspect with official `model_overview`, `model_read`, `model_query_params`, and `model_resolve_params`.
2. Before structural edits, load `building-simulink-models`; satisfy the `.satk/reuse-libraries.json`, block-policy, and library-KG gate. Use `model_edit` one scope at a time.
3. After each edit, run `model_read`; after each completed scope, run `model_check`. If an edit is partial, run both immediately.
4. Route project paths, referenced models, callbacks, and dictionaries through `managing-simulink-projects`.
5. Route simulation through `simulating-simulink-models` with `Simulink.SimulationInput` and `Simulink.SimulationOutput`.
6. Route persistent model behavior tests through `testing-simulink-models` and `model_test`. Use MATLAB unit tests only for repository utilities.
7. Route Model Advisor through `checking-model-compliance`. Never claim legal or certification compliance from a check result.
8. Before handoff, invoke `$simulink-model-auditor` for the generic audit and its FOC specialization. If the companion Skill is not installed, report that dependency instead of silently weakening the gate.

Do not bypass `model_edit` with `evaluate_matlab_code` plus `add_block`, `add_line`, or `set_param` for agent-driven structural edits.

## FOC execution workflow

1. Classify the request as algorithm unit, closed-loop simulation, deployment controller, or migration. Identify the allowed changes and the interfaces, settings, and behavior that must stay fixed. Route audit-only requests to `simulink-model-auditor` without editing.
2. Inspect the existing model, project, dictionary, callbacks, referenced models, solver, rates, code mappings, and target settings. Preserve tuned gains and hardware timing without evidence for changing them.
3. Read only the needed references: `control-architecture.md`, `style-guide.md`, `embedded-codegen-contract.md`, `verification-checklist.md`, and `hardware-commissioning-safety.md`. For any target-hardware integration, observer, Hall/encoder feedback, calibration, or vendor-SDK migration, also read `hardware-integration-and-observers.md`.
4. Build and verify only the stages in scope. For a full drive, work through transforms, modulation, current control, startup/handoff, speed control, and any requested estimator. For a Park transform alone, check known input vectors against the project's angle and sign convention. Do not add a drive or change downstream gains to make the test pass.
5. For a deployable controller, keep one explicit generated boundary such as `FOC_Controller`. Keep inverter, motor, stimuli, scopes, and desktop logging outside it.
6. For a scheduled controller, derive the fast task from the PWM/current-acquisition timing contract. Make slower tasks integer multiples and define every crossing explicitly.
7. Run official structural checks, focused simulations, behavior tests, Model Advisor, generic audit, and FOC audit. Use the audit profile for the requested deliverable.

When the input contains a vendor example, generated teaching project, or the numbered STM32G4 corpus, map its peripherals and firmware into the platform-independent contracts in `references/hardware-integration-and-observers.md`. Treat examples as teaching milestones or board baselines. Migrate only a verified controller boundary into the deployment model; generated example code alone is not production evidence.

## Choose the deliverable before applying the build gate

- Whenever using `simulink-readable-modeling` to build or edit a model, apply its modeling-mode question before editing. For a runnable simulation, keep default stimuli in the model, use the auditor's `simulation` profile, and verify the default run with only the selected files.
- For MCU/DSP deployment or the build helper below, use the `deployment` profile and satisfy its dictionary and target checks. If the model supports both workflows, build its designated controller subsystem using the same model and dictionary. Use a separate deployment project when target-specific requirements call for one. Compare the same sampled inputs and controller outputs across simulation and generated C when the toolchain is available.

## FOC contract

Apply the relevant items to the requested scope. Preserve existing conventions across its boundary and flag conflicts separately.

- Fast path: `abc current -> Clarke -> Park -> dq PI -> inverse Park -> SVPWM`.
- Limit `iq_ref` and the dq voltage vector. Provide anti-windup for every actuator or reference saturation.
- Define angle units, electrical/mechanical meaning, direction, zero position, pole-pair conversion, and wrap range.
- Model disabled, alignment, open-loop ramp, transition, closed-loop, fault, and reset behavior explicitly. Verify bumpless handoff.
- Hide Hall, encoder, SMO, Luenberger, EKF, or other estimator internals behind a stable rotor-feedback interface.
- Prefer inspectable blocks for transforms and PI. Use MATLAB Function or Stateflow for stateful logic only when code generation remains supported.

## Embedded contract

- Use fixed-step discrete execution and an explicit PWM/current-acquisition-derived base period.
- Preserve the real production hardware, word sizes, and project language standard. The current deployment audits check `ert.tlc` and C99. The FOC audit also matches `ARM` or `Cortex` in `ProdHWDeviceType`. If the target is outside this profile, report the failing check and stop the gated build. Never substitute an unrelated target to pass an audit.
- Use `single` deliberately; retain boolean, integer, fixed-point, or wider accumulator types where required.
- Keep calibrations and firmware interfaces in version-controlled data definitions. Document units, ranges, types, sample times, validity, reset behavior, and ownership.
- Inspect generated entry points, scheduling, parameter representation, memory, stack, traceability, and WCET.
- Bind the target's PWM timebase, synchronized current acquisition, analog front end, hardware trip, position capture, and telemetry through one documented hardware-adapter boundary.
- Require an explicit one-time generated-model initialize call and a documented fast-step call from the PWM/current-acquisition timing path.

## Explicit build gate

Use this helper only when the user has explicitly authorized building the specified target. A model edit or audit alone does not authorize a build. Verify the resolved model file and actual controller path against the request before setting `ConfirmBuild=true`.

```matlab
addpath(fullfile(FOC_SKILL_DIR, 'scripts'));
addpath(fullfile(AUDITOR_SKILL_DIR, 'scripts'));
build = run_embedded_foc_codegen('motor_control.slx', ...
    'ControllerPath', 'motor_control/FOC_Controller', ...
    'ConfirmBuild', true);
```

The helper runs both deployment audits with compilation enabled and calls `slbuild` internally. Do not call it again. A missing confirmation or any FAIL blocks the build. Report remaining WARN items separately, even if the build succeeds. Establish control behavior, target timing, and hardware protection with their own evidence.

Before energizing hardware, read `hardware-commissioning-safety.md` and stop if independent overcurrent protection, safe gate disable, emergency shutdown, current-limited power, sensor calibration, or dead-time evidence is missing.

## Completion evidence

Report the changed model/boundary, control mode, rotor feedback, fast/slow periods and trigger, interface units/types/limits, official tools and tests actually run, audit/Model Advisor results, build authorization, unresolved assumptions, and unavailable products. For target deployment, also report the `ControlPlatformProfile`, peripheral timing, current/voltage calibration, hardware trip behavior, observer comparison evidence, firmware initialize/step integration, vendor-SDK ownership, and telemetry update ownership.
