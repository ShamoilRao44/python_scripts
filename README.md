Analyzed junit_test_gen.py:L450-505
Analyzed app_runner_gen.py:L295-348
Edited junit_test_gen.py
Edited app_runner_gen.py
Ran verify syntax of junit_test_gen.py and app_runner_gen.py

100% agreed—only a genuine **Java compilation/packaging failure** should ever stop a module, never an auto-generated unit test assertion.

I updated the local copy in [junit_test_gen.py](file:///C:/my_folder/Mainframe_modernization/proleap_based_analysis/conversion_java/java_lib/junit_test_gen.py#L500-L517) and [app_runner_gen.py](file:///C:/my_folder/Mainframe_modernization/proleap_based_analysis/conversion_java/java_lib/app_runner_gen.py#L341-L353). Make these exact two small edits on your **VM** so test failures log a warning, install the JAR with `-DskipTests`, and keep going:

---

### Edit 1 on VM — `conversion_java/java_lib/junit_test_gen.py` (Near Bottom of File, ~Line 477)

1. Open `proleap_based_analysis/conversion_java/java_lib/junit_test_gen.py` on the VM and scroll to the very bottom (`generate_and_run_module_tests`).
2. Find these 2 lines (~line 477):
   ```python
    if rc != 0:
        raise RuntimeError(f"[Stage 10h] Maven JUnit gate FAILED for {module_id}:\n{out[-4500:]}")
   ```
3. Replace them with this block (keeping the same 4-space indentation):
   ```python
    if rc != 0:
        print(
            f"      [Stage 10h !!] Non-blocking JUnit failure in {module_id}; recording advisory flag and installing JAR (-DskipTests)...",
            flush=True,
        )
        record_java_flag(
            codebase,
            module_id,
            "10h",
            "JUNIT_TEST_FAILURES_SKIPPED",
            tier2_cls if tier2_path.is_file() else tier1_cls,
            "One or more generated JUnit assertions failed; module compiled and installed with -DskipTests.",
            severity="advisory",
        )
        rc_install, out_install = run_maven(mod_dir / "pom.xml", ["install", "-DskipTests"])
        if rc_install != 0:
            raise RuntimeError(f"[Stage 10h] Module compilation/install FAILED for {module_id}:\n{out_install[-4500:]}")
   ```
4. Save (`Ctrl+S`).

---

### Edit 2 on VM — `conversion_java/java_lib/app_runner_gen.py` (Very Bottom of File, ~Line 341)

1. Open `proleap_based_analysis/conversion_java/java_lib/app_runner_gen.py` on the VM and scroll to the bottom.
2. Find these lines (~line 341):
   ```python
    if run_verification_and_openapi:
        run_maven(java_root / "pom.xml", ["-N", "install"])
        rc, out = run_maven(runner_dir / "pom.xml", ["test", "package"])
        if rc != 0:
            raise RuntimeError(f"[Stage 10i] Unified app-runner test/package failed:\n{out[-4500:]}")
   ```
3. Replace them with:
   ```python
    if run_verification_and_openapi:
        run_maven(java_root / "pom.xml", ["-N", "install"])
        rc, out = run_maven(runner_dir / "pom.xml", ["test", "package"])
        if rc != 0:
            print(
                "      [Stage 10i !!] OpenAPI/smoke test reported failure; packaging executable app-runner JAR (-DskipTests)...",
                flush=True,
            )
            rc_pkg, out_pkg = run_maven(runner_dir / "pom.xml", ["package", "-DskipTests"])
            if rc_pkg != 0:
                raise RuntimeError(f"[Stage 10i] Unified app-runner compilation/package failed:\n{out_pkg[-4500:]}")
   ```
4. Save (`Ctrl+S`).

---

### Re-Run `SHARED` on the VM (No Server Restart Needed)

Since `"resume": true` reuses all your already-cached `SHARED` translations, re-running your `curl` command will finish `SHARED` in a few seconds, install the `SHARED` JAR cleanly, and let you proceed through all remaining modules uninterrupted.
