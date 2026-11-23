# RFC: Porting the Rover Object Detection Stack to ROS 2 Jazzy

| Field | Value |
|---|---|
| Author | Robert Thurman |
| Date | 2026-10-25 |
| Status | Proposed |
| Decision Date | TBD |
| Deciders | Jared, Zion, Noah |
| Superseded By | N/A |

## 1. Problem and Context

**The project.** We are a student rover team entering the University Rover Challenge (URC) 2027, held June 2-5, 2027 at the Mars Desert Research Station in Utah (URC 2027 Requirements and Guidelines, §3.a.iv), and CIRC Summer 2027, the Canadian International Rover Challenge, held August 6-9, 2027 in Drumheller, Alberta (CIRC 2027 Rules and Guidelines, General §1). URC's Autonomy Mission requires the rover to find posts marked with ArUco tags (4x4_50 library, 20 x 20 cm faces) and stop within 1 m (§1.e.xii, §1.e.xvii), to recognize a sign or gesture from an astronaut (§1.e.vi), and to pick up a rock pick hammer (§1.e.viii). Equipment Servicing uses ArUco-guided autonomous typing (§1.d.ii). CIRC's Automated Demolition and Clearing task reads five ArUco markers on a job board and locates a detonation button by four markers; Reactor Recovery locates debris by warning-light color (CIRC 2027 Competition Tasks page). CIRC uses the 4x4_100 ArUco dictionary and requires the scanning software to run on the rover or base station and show its result to the judge automatically (Autonomy Guidelines); URC uses 4x4_50. Object detection reads camera frames, runs a trained model, and publishes what it sees (class, position, confidence) for navigation and mission logic. The migration changes only the platform, not what the detector looks for. We have not yet checked it against the 2027 ArUco requirements; Section 4, step 3 does. 

**The part this decision touches.** The detector is the only major subsystem still on the old software stack. The rest of the rover is moving to Ubuntu 24.04 and ROS 2 Jazzy. **What the old system contains:** a ROS 2 detector that uses the rover's cameras to find objects so the rover can complete tasks. It was written for Ubuntu 22.04 and ROS 2 Humble and "works, but only there." Adding a new object class today means editing code in several places.

**What Jazzy changes:** Jazzy is a long-term-support release with Ubuntu 24.04 as a Tier 1 platform, and it recommends Gazebo Harmonic through new `gz_*_vendor` packages (ROS 2 Jazzy release page, https://docs.ros.org/en/jazzy/Releases/Release-Jazzy-Jalisco.html). For our code, that means editing it to work with the new package versions. The team chose these packages expecting better performance and easier integration of new features. Neither is measured yet; Section 4, step 4 tests the first. The packages move from their Humble versions to their Jazzy versions.

**The decision.** This RFC decides one thing: how to bring the detector onto Jazzy, by porting the existing code, rewriting it, or leaving it alone. Maintainability is a criterion for judging them, not a second decision. A larger redesign would need its own RFC; Option A includes only a limited refactor that must pass the Section 4 checks.

**Why now, and what happens if we do nothing.** The rest of the rover is moving to Jazzy, and the detector cannot exchange messages with it until ported. URC's Preliminary Design Review is due December 2, 2026, and judges assess readiness then (§3.a.ii). The System Acceptance Review, due March 5, 2027, is a competitive demonstration of each mission's capabilities, and only the top 36 teams are invited to the field (§3.a.iii). The URC Autonomy Mission is worth 100 of 500 points (§1.a.i, §1.e), and CIRC allocates part of its task points to autonomy (Rover Rules §8). If we do nothing, the rover cannot complete these detection tasks, or must run a second, unsupported environment alongside the main one, and we lose review points and testing time.

## 2. Options

### Option A: Port the existing system and refactor as we go

Keep the current model, nodes, and message flow. Update dependencies and APIs for Jazzy, fix what breaks, then clean up what makes changes hard (hard-coded class lists, scattered configuration).

- **Benefits:** The model and pipeline worked on the old setup, so accuracy and speed only need re-measuring. Effort goes into what is actually broken.
- **Costs:** Time is low only if the code's coupling to old APIs is shallow, which is unverified. Refactoring while porting risks masking regressions, and old design weaknesses stay.
- **Right choice when:** the old code builds and publishes one correct detection on Jazzy within the Section 4 time box, and baseline accuracy and speed are acceptable for the competitions.

### Option B: Rebuild the detector from scratch on Jazzy

Design a new package for Jazzy, retrain or fine-tune a model, and write a new interface to the rover.

- **Benefits:** A clean code base with current ROS 2 patterns.
- **Costs:** Medium to high time. We would rebuild capture, retrain and validate a model, and rebuild the output interface before testing anything new. Performance is unknown until training finishes, and we could end up less accurate than today.
- **Right choice when:** the old code cannot build and run without rewriting most of it, or the baseline shows the current model is not good enough for the competitions, so retraining is needed anyway.

### Option C: Do nothing

Leave the detector as is while the rest of the rover runs on Jazzy.

- **Benefits:** Zero effort now.
- **Costs:** The detector cannot join the new system. We would run two incompatible environments with a fragile bridge, or go without detection, and the old environment gets harder to reproduce as its packages age.
- **Right choice when:** the team decides to forgo the detection-dependent points. CIRC does not require autonomy (Rover Rules §8), but URC's Autonomy Mission carries 100 of 500 points, so C is the baseline to beat.

## 3. Technical Tradeoff Analysis

**Platform support (outside evidence).** Jazzy is a long-term-support release supported until the end of May 2029, with Ubuntu 24.04 as a Tier 1 platform (Open Robotics announcement, https://openrobotics.org/blog/2024/5/ros-jazzy-jalisco-released; release page, https://docs.ros.org/en/jazzy/Releases/Release-Jazzy-Jalisco.html; REP 2000, https://www.ros.org/reps/rep-2000.html). A and B both land on a supported combination. C leaves the detector on Humble, which is supported only until May 2027, before CIRC, and is not supported on Ubuntu 24.04 (distribution table, https://docs.ros.org).

**Performance.** A keeps the trained model, so we expect similar accuracy and speed, but that is an expectation: no baseline is recorded yet, and newer libraries or camera drivers can change preprocessing or latency. No baseline is recorded yet; Section 4, step 1 produces it. B has no performance data until a new model is trained, and matching the old numbers will likely take at least one full train-evaluate-fix cycle. Our labeled dataset is not yet inventoried, adding to B's uncertainty.

**Complexity.** A's work is, in the team's assessment, editing existing code to use the new package interfaces: changed imports, replaced deprecated calls, updated message and launch definitions. The Jazzy release notes, with their long-form changelog, list changes since the previous release and give us a checklist to size the work (https://docs.ros.org/en/jazzy/Releases/Release-Jazzy-Jalisco.html). Changelog entries are not yet matched to our packages. B is more complex because we would build and validate capture, inference, and publishing from nothing.

**Maintainability.** This is B's real advantage: a fresh design can make "add a new object" a configuration change. A reaches part of that only by refactoring. Mixing port and refactor hides which change broke something, so we port first, pass the baseline checks, then refactor in small commits that re-run them.

**Evidence from this project.** The team has observed that the old detector does not run on Ubuntu 24.04 with Jazzy. We have not yet run a recorded test build, so we have no error counts. That build is the spike's first step, and its results (errors by type, and files using deprecated APIs) will be added here before a decision.

**Uncertainty.** We do not know how tightly the old code depends on old APIs, or whether the old model is accurate enough for the 2027 rules, so time estimates are guesses. The recommendation is cheap to reverse if the build test goes badly.

## 4. Recommendation and Verification Plan

**Recommendation: Option A, with a time box.** The analysis supports A: it preserves the model and pipeline that worked and spends effort on what is broken, platform compatibility. Refactoring A in checked steps captures part of B's maintainability advantage. C fails the basic requirement of running on the new system. A rests on one unverified assumption, that the old code is not deeply tied to old APIs, so the plan tests it first.

**Time box and fallback.** The port gets a fixed one-week spike, so a go or no-go is known well before the end of fall term, our internal deadline. If the old code then cannot build on Jazzy and publish one correct detection from recorded data, we move to Option B, reusing any capture or interface code that worked.

**Verification plan.** Anyone can run each step, and each fails visibly.

1. **Baseline before any change.** On the old system, run the detector over a fixed, recorded test set (a rosbag or image folder we record in the practice environment before the port begins) that includes frames with each target object, frames with none, and difficult conditions (low light, partial occlusion, ArUco tags at 0.5-1.5 m height, rain or mud, and night frames without onboard IR or light, since CIRC includes a night task and penalizes emitted light in one area). Include both ArUco dictionaries (4x4_50, 4x4_100) and tags down to 5 cm. Record precision, recall, p50 and p95 latency, and frames per second on rover hardware; commit the results.
2. **Build check.** In a clean Ubuntu 24.04 container or fresh install with Jazzy, `colcon build` must complete with zero errors and no missing dependencies listed in `package.xml`. Failure: any error.
3. **Function check.** Replaying the recorded test set with `ros2 bag play` must produce detection messages on the expected topic, with the expected message type and frame ID. The decoded marker ID must also appear on a screen automatically, as CIRC requires, with no manual lookup. Failure: no messages, wrong type, ID not shown, or detections on no-object frames.
4. **Accuracy and speed check.** Re-run the baseline test set on the ported system. Acceptance: recall within 2 percentage points of baseline, precision within 2 points of baseline, p95 latency no more than 20% worse, and no drop below the frame rate the navigation stack needs (rate read from the navigation code and recorded with the baseline). Failure blocks the merge. If the new packages really run better, p95 latency should improve, testing the team's claim directly. The deciders may adjust these thresholds only before the port starts.
5. **Soak test.** Run 30 minutes in the practice environment. Acceptance: no crashes, no memory growth over 10%, no dropped-message warnings.
6. **Hardware test.** Run the full rover in the practice environment, then on the real rover (our existing merge gate).
7. **Refactor check.** After each refactoring commit, re-run steps 2 through 4. Acceptance test for "more maintainable": adding a test object needs edits only to configuration and model files.


## 5. Constraints That Bind the Decision

The options raise four possible constraints. We checked each.

- **Code licenses.** Option A modifies our old code and dependencies, and Option B adds new ones. We have not yet audited them; the spike lists each license from `package.xml` and `LICENSE` files. We expect open source, but must confirm none is copyleft (such as AGPL) in a way that restricts distributing our software. If one is, that dependency is replaced.
- **Model weights and training data.** The old weights may carry the license of the pretrained model they came from, and our training images may include outside material. This affects A (keeps the weights) and B (retrains). We have not yet recorded their origin or license. If either is non-commercial or no-redistribution, we confirm competition use fits first. CIRC requires rovers to be "substantially designed, built, and programmed by team members" (Rover Rules §5), so we will ask the organizers (contact@cstag.ca) whether open-source libraries and pretrained weights qualify. A "no" favors retraining on our own data.
- **Competition rules and data.** Neither rulebook states terms for using competition-provided data (URC says only that it will try to provide a 1 m elevation map, §1.e.xiii), and neither restricts software. CIRC may use imagery of participants and rovers (General §6) and bars scouting a task before completing it (Site Access), so test data must come from our own mock-ups. The binding rule is cost: URC caps fielded equipment at $26,000, including computers, and counts donated or re-used items at full value (§3.c.iii, §3.c.vi, §3.c.ix). New inference hardware, most likely under Option B, counts against it, so we check its cost first.
- **Personal data.** The camera could capture bystanders, but inference runs on the rover and nothing leaves it, so this does not bind.

None rules out an option today, but a copyleft dependency or restrictive weights license could change the decision, so we check both first.

## 6. Delegation and Validation

**What was handed to AI tools.** Nothing so far, because our coding environment does not support built-in AI tooling well. We plan to use assistants only for explaining concepts (confirmed against official documentation), library syntax, and debugging error messages, not for whole nodes, message definitions, or the evaluation script.

**Checks that make this reasonable.**
- Work happens on a separate branch that merges to main only after running on the practice environment and the real hardware (an existing gate).
- Steps 2 through 5 are checks any AI-suggested change must pass. A change that compiles but alters behavior fails the accuracy check.
- Rollback is reverting to main or reverting commits. Main keeps the old working state until the port passes.
- We have no formal review gate, so for this work a team member other than the author reads each merge request first.

**Where I validate myself, and why.**
- **The baseline.** I record and check these numbers by hand, because every threshold is measured against them and a wrong baseline makes a regression look like success.
- **The test set.** I review the recorded set and labels, because missing hard cases or wrong labels make passing checks meaningless.
- **Message interfaces and topic names.** I check these against what navigation expects, because a mismatch fails silently.
- **Licenses.** I read the license and weights terms myself, because a wrong assumption is expensive to fix late.
- **Any AI-suggested change to inference or preprocessing.** I verify it against the baseline, because small changes here shift accuracy without errors.

I have not yet done a personal check; this is a proposal.

## Decision

Status: **Proposed.** No decision has been made. The deciders (Jared, Zion, Noah) have not yet reviewed it. This section will record the outcome (accepted, rejected, or superseded), the date, and any conditions.

## Revision Log

| # | Feedback point (peer review) | Changed / Declined | Section | What changed / reason |
|---|---|---|---|---|
| 1 | The request combines two choices: what old software to retain and how to improve maintainability. | Changed | 1 (The decision) | Reduced to one decision (port, rewrite, or nothing). Maintainability is a criterion, and a larger redesign is moved to a separate RFC. |
| 2 | A newcomer would not know what the old system contains. | Changed | 1 (What the old system contains) | Added a paragraph: Humble-era ROS 2 detector on Ubuntu 22.04 that uses cameras to find objects. |
| 3 | A newcomer would not know what Jazzy changes. | Changed | 1 (What Jazzy changes) | Added LTS status, Tier 1 platform, and Gazebo Harmonic, cited to the release page, plus the team's package-change rationale and the move from Humble to Jazzy. |
| 4 | Performance, complexity, and time comparisons have no completed citations or project evidence. | Changed | 3 | Platform and complexity claims are now cited. Project evidence depends on the test build and baseline, which are not yet run. |
| 5 | The Jazzy links and test-build results are placeholders. | Changed | 3, References | Links completed. Section 3 now states that the test build has not been run yet and what it will record. |
| 6 | Claims such as "performance is known" are unsupported. [The rest of this comment was cut off.] | Changed | 3 | Reworded as an expectation pending the baseline. |

## References

- ROS 2 Jazzy Jalisco release page: https://docs.ros.org/en/jazzy/Releases/Release-Jazzy-Jalisco.html
- REP 2000, ROS 2 Releases and Target Platforms: https://www.ros.org/reps/rep-2000.html
- University Rover Challenge 2027, Requirements and Guidelines (Mars Society), http://urc.marssociety.org
- CIRC 2027 Rules and Guidelines and Competition Tasks pages (CSTAG), https://circ.cstag.ca
- ROS 2 Jazzy Jalisco released (Open Robotics): https://openrobotics.org/blog/2024/5/ros-jazzy-jalisco-released
- ROS distribution support table: https://docs.ros.org
- old rover repository https://github.com/OSURoboticsClub/Rover_2023_2024
