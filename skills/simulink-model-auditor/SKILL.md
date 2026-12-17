---
name: simulink-model-auditor
description: Audit any Simulink model or subsystem without changing it. Use for solver and sample-time review, compiled data types, structural risks, model references, library links, dictionaries, code-generation readiness, Model Advisor planning, or FOC-specific checks. Combines generic checks with MathWorks official Simulink Skills and MATLAB MCP evidence.
---

# Simulink Model Auditor

Use this Skill for read-only, evidence-based review of arbitrary Simulink models. It is domain-neutral by default; add the FOC specialization only when the model is a PMSM/BLDC FOC design. It does not silently edit or save models.

## Official inspection route

Read `references/official-toolkit-integration.md` before auditing.

1. Verify the requested file against the loaded model's full path. If a different file with the same name is open, use a clean session or resolve the conflict before auditing. Preserve unsaved work. Identify whether the evidence describes an in-memory revision or the saved file.
2. Use `model_overview` to map hierarchy and interfaces, then `model_read` for the target scope.
3. Use `model_query_params` for exact configuration, sample-time, signal, and code-generation parameters. Use `model_resolve_params` for workspace/dictionary references.
4. Use `model_check` for unconnected ports, dangling lines, and Stateflow lint. Record its result separately from the MATLAB audit script.
5. Use `managing-simulink-projects` for project path, referenced models, dictionaries, and dependency health.
6. Use `checking-model-compliance` for Model Advisor standards. Report findings, never declare legal/certification compliance.
7. Use `simulating-simulink-models` with `SimulationInput` when the user asks for dynamic evidence.
8. Use `testing-simulink-models` and `model_test` for persistent model behavior tests. Use `matlab-testing`/`run_matlab_test_file` only for this Skill's utility scripts.

The MATLAB scripts provide repeatable local evidence; the official MCP tools provide topology, structural diagnostics, and exact tool provenance. Neither layer substitutes for the other.

For a disposable demonstration model, run `create_simulink_audit_example`. It creates a small valid or intentionally unsafe fixture; never treat it as a controller design or use it to bypass official `model_edit` on user models.

## Choose the audit lane

- Any model: run `audit_simulink_model` with `Profile="simulation"` or `"deployment"`.
- FOC model: resolve the controller boundary first. Run both audits on the same model revision and profile. Pass the same path as generic `Scope` and FOC `ControllerPath`. If the boundary cannot be determined, label whole-model or discovery results explicitly and report the unresolved controller scope.
- Teaching example: use `simulation`. For SLX-only delivery, verify parameters resolve from the model itself and that the model runs alone. A missing-dictionary warning is expected for that format. For `.slx` + `.sldd` delivery, verify the companion data dictionary resolves and the pair runs in isolation. Treat a missing companion dictionary as a packaging failure for that format.
- Production controller or code generation through the FOC build helper: use `deployment`. This profile treats a missing or unresolved data dictionary as a failure. Audit the designated controller scope in the teaching model if it is also the build source, or audit the separate deployment project when required by the target.
- Compliance request: run the appropriate official Model Advisor workflow after structural checks; do not infer a standard from the model name.
- Fix request: stop the audit-only lane, get explicit permission, and hand the edit to `building-simulink-models` or the relevant execution Skill. Re-run both official and local audits afterward.

## Generic audit

```matlab
addpath(fullfile(AUDITOR_SKILL_DIR, 'scripts'));
report = audit_simulink_model('any_model.slx', ...
    'Profile', 'simulation', ...
    'OutputFile', 'artifacts/simulink-audit.json');
```

Deployment profile is fail-closed for missing production configuration, broken model references or library links, structural unconnected ports, non-discrete compiled rates, and unexpected `double` controller/interface data. A warning means review is still required; `READY` is not certification.

## FOC specialization

Use the actual file and path returned by inspection. For a simulation review, set `profile` to `'simulation'` for both calls.

```matlab
addpath(fullfile(AUDITOR_SKILL_DIR, 'scripts'));
modelFile = 'motor_control.slx';
controller = 'motor_control/FOC_Controller';
profile = 'deployment';

generic = audit_simulink_model(modelFile, ...
    'Scope', controller, 'Profile', profile, 'Compile', true, ...
    'OutputFile', 'artifacts/simulink-audit.json');
foc = audit_embedded_foc_model(modelFile, ...
    'ControllerPath', controller, 'Profile', profile, 'Compile', true, ...
    'OutputFile', 'artifacts/foc-audit.json');
```

The specialization checks controller/plant separation, boundary timing, Rate Transition settings, recognizable PI limits and anti-windup, compiled rates/types, dictionary, ERT/C99, and numeric options. Solver and dictionary settings apply to the model. Rate Transition and PID discovery scan the whole model. Attribute findings by actual block path before assigning them to the controller.

The FOC deployment check `hardware.production_target` matches `ARM` or `Cortex` in `ProdHWDeviceType`. Report a mismatch as a limitation of the current profile for other architectures. Preserve the FAIL and the actual target configuration.

## Reporting rules

Interpret each report separately. `READY` means the executed script checks passed. `REVIEW` means warnings with no FAIL. `NOT_READY` means at least one FAIL. Identify skipped, unavailable, or failed runs explicitly. Never report a missing result as a pass.

Always report:

- model path, scope, MATLAB release, profile, and whether compilation succeeded;
- official MCP calls actually run and any unavailable/licensing failures;
- PASS/WARN/FAIL counts with check IDs and evidence;
- assumptions and checks that are heuristic or require Model Advisor, simulation, SIL/PIL, target timing, or hardware evidence;
- whether the model was changed (this Skill should say “no model changes”).

Never call `slbuild` from an audit. Never claim “the model is compliant,” “safe,” or “ready for hardware” from these reports alone.
