# Experiment Log

This document records the measurements behind the design choices in this project. It is written for maintainers and reviewers who want to know why the current settings look the way they do. Every entry follows the same structure: question, scope, method, data, result, and status.

Three status labels are used:

- **Active**: the current behaviour, kept because it measured best.
- **Deprecated**: tested and removed, or superseded by a better design.
- **Do not change**: looks wrong at a glance but measured better than the alternatives. Reversing it requires a full benchmark, not a code review.

Two measurement conventions matter throughout this document. First, fitness is a training signal, not a ranking of model quality: it depends on a scoring formula and on where the car spawned. Model quality is measured instead by **held-out evaluation**, running a genome from a fixed set of start positions and counting how many of those starts complete at least one lap (the "served" count). Second, every comparison uses a fixed random seed and the same harness, so a difference can be attributed to the one variable that changed.

**Scope of the measurements.** All four tracks share one NEAT configuration file, so the parameters are common in code. The evidence behind them is not common. Every tuning result in section 1 was measured on spline, and section 2 contains experiments specific to the figure eight. Ring and trioval have stored champions and validated start grids, but no independent parameter sweep. Each entry below carries a scope label stating where the result was actually measured. Applying a spline-derived setting to another track remains an assumption until it is measured on that track.

---

## 1. Training recipe (spline)

### 1.1 The 200-generation window

**Question.** Is 100 generations enough to judge a training run?

**Scope.** Spline only. The seeds, generation counts, and held-out starts below all come from spline runs.

**Method.** Long runs with a fixed seed, sampled with a 20-start held-out evaluation at each checkpoint.

**Data.** For seed 4242, at generation 100 the peak fitness was 7,549.9 and 0 of 20 starts completed a lap. At generation 200 the peak reached 21,664.6 and 20 of 20 starts served. The jump happened at generation 150. Extending from 200 to 500 generations produced no further gain and cost 2,780 seconds. Across three seeds, breakthroughs landed between generation 90 and 150.

**Result.** Conclusions drawn at 100 generations were an artifact of the cut-off, not a property of the algorithm. The apparent 25 percent failure rate, the 7,450 plateau, and the binary pass/fail pattern all disappeared once the window covered the breakthrough region.

**Status.** Active. Train for roughly 200 generations, then stop. Do not compare configurations at shorter windows.

### 1.2 Baseline beats every tested parameter change

**Question.** Can the default NEAT parameters be improved for the spline training task?

**Scope.** Spline only. The variants were compared on the spline training task, not on all four tracks.

**Method.** Four variants against the baseline, four seeds each, 200 generations, same harness, one parameter changed per variant.

**Data.** Mean laps over 20 held-out starts:

| Variant | mean20 | Runs reaching 20 of 20 |
|---|---|---|
| Baseline | 3.42 | 3 of 4 |
| elitism = 2 | 2.59 | 3 of 4 |
| compatibility threshold 2.0 | 2.42 | 2 of 4 |
| species elitism = 2 | 1.78 | 2 of 4 |

Earlier 100-generation sweeps also tested max stagnation 40 (mean 0.90), max stagnation 10 (0 of 4 runs), and node add probability 0.4 (mean 0.74). Each lost to the baseline at that window as well.

**Result.** No tested parameter change beat the baseline. The 200-generation numbers are milder than the 100-generation ones: elitism 2, for example, still reached 20 of 20 on three seeds, it simply averaged lower.

**Status.** Keep every parameter at its current value.

### 1.3 Configuration reshuffles which seeds win

**Question.** If no configuration is better on average, is there any value in keeping several?

**Scope.** Spline only. Which seeds win depends on that track's fitness landscape.

**Method.** Four variants against the baseline, four seeds each, 200 generations, with a 20-start held-out evaluation at the end of each run.

**Data.** Different configurations won on different seeds. The species-elitism variant produced the best model on seeds 12345 and 777 (3.54 and 3.50 laps, against 3.44 and 3.24 for the baseline) but failed completely on the other two. Seed 999 was rescued only by the baseline. Running the baseline together with that variant and keeping the better result gave a usable champion on 4 of 4 seeds, against 3 of 4 for the baseline alone.

An earlier 20-run sweep at 100 generations reported a 7 of 20 success rate and reached the same conclusion about configuration diversity. Those particular numbers are not reliable, because the cut-off sat on the edge of the breakthrough window. The 200-generation result above is the one that holds.

**Result.** Changing a configuration reshuffles which seeds get a winning draw. It does not raise the mean. Configuration diversity is more useful than tuning one configuration.

**Status.** Active. When a seed fails, try a second configuration rather than editing the current one.

### 1.4 The spline progress term uses an absolute index

**Question.** The spline track scores progress with the absolute path index rather than distance relative to the spawn point. This looks like a defect. Should progress be relative?

**Scope.** Spline only, and specific to its progress formula.

**Method.** Head-to-head A/B runs using runtime patching only, with the training source untouched. Four seeds, 100 generations, held-out evaluation. A capped relative variant was tested separately with the same harness.

**Data.** Uncapped relative progress averaged 1.77 against 2.56 for the baseline, with all four seeds worse or equal. Under the absolute index, a car spawned at path index 240 earned 3,579.8 points after driving 51.6 pixels, of which 3,360 came from the spawn index alone. A car that drove 412.8 pixels, about eight times farther, from index 3 scored only 1,366.4. Capped relative progress reached a mean of 0.89 with 1 of 4 successes, against 2.56 and 3 of 4 for the baseline.

The capped variant did produce the most robust single model in the project: 20 of 20 starts served with a minimum of 3.46 laps, against 18 of 20 with two blind spots for the stored baseline champion.

**Result.** The absolute index is not noise. Because it saturates after one lap, it discounts the task for roughly half of the spawns, which makes the benchmark easier inside a 200-generation budget. Removing that discount makes training harder. The relative variants lost as training configurations even though one produced a strong display model.

**Status.** Do not change. The absolute index and the rolling curriculum are one mechanism. Both relative variants lost to it as training configurations in head-to-head tests.

### 1.5 Fitness does not rank models

**Question.** A model with the highest stored fitness can still be a poor driver. Why?

**Scope.** Spline only. The stored genomes compared here are spline champions.

**Method.** Held-out evaluation from a fixed set of start positions, first with 5 positions and then with 20.

**Data.** In a 20-start comparison of stored models, the highest-fitness spline genome (fitness 21,916.6) served only 18 of 20 starts, with two blind spots where it died after 0.02 laps. A genome with lower fitness (17,142.6) served 19 of 20, and a third served 20 of 20 with a minimum of 3.46 laps. Five-point sampling happened to hit one of the blind spots and misclassified a strong model.

**Result.** Fitness is tied to a scoring formula and a spawn distribution, so it can be gamed. Lap completion from fixed starts is the comparable measure.

**Status.** Active. Use 20 held-out starts to judge a model; use 5 only for a first pass.

### 1.6 The green champion replay car

**Question.** Is there a 31st car that replays the all-time best genome?

**Scope.** All tracks. This is shared training code; the measurements came from spline runs.

**Method.** Instrumented real training runs over two generations.

**Data.** The population is always 30 genomes. A green showcase car appears only when the session champion genome is no longer on the field, which happens when its species is removed by stagnation or when a same-score genome with a higher key takes its slot. The showcase car is excluded from the evaluation set, so it has no effect on fitness, speciation, or stored models.

**Result.** The model in the saved file and the green replay car are different champions. The saved model never drives; it only acts as a write threshold. The green car drives the current session champion.

**Status.** Active.

### 1.7 Mechanisms that were tested and removed

Several mechanisms were implemented and measured, then removed because they did not help or made training worse. They are listed here so the same ground is not covered twice.

**Scope.** Spline. The curriculum variants are spline-specific by design; the other two were measured on the same spline harness.

- A stagnation watchdog that restarted the population after 30 generations without progress. It was removed. Automatic population restarts conflict with training that is meant to run once from zero.
- Protected evolution hooks that capped the champion species' share of offspring and gave young species a grace period. They were removed after the baseline beat them.
- A fixed multi-spawn curriculum and a staged curriculum, both specific to the spline track. Both were removed. The rolling curriculum that remained is the version that produced successful runs.

**Status.** Deprecated. These are not dormant features to re-enable; they are alternatives that lost a measurement.

---

## 2. Track mechanics

### 2.1 Figure eight: reverse driving is terminal

**Question.** Can the rule that kills reverse driving reject a normal U-turn?

**Scope.** Figure eight only.

**Method.** Scripted car following across eight start positions, plus a direct measurement of the car's turning radius on the 74-pixel-wide road.

**Data.** Accumulated tangent projection over 40 pixels triggers elimination. The car's full-lock turning radius is 51 pixels, larger than the 37-pixel half width, so a U-turn cannot physically fit on the road. Reverse motion can only occur in the wide crossing area. Normal driving survived 5,400 frames with a maximum reverse projection of 3.4. Deliberate reverse driving was stopped within 10 frames.

**Result.** False positives are unlikely because the manoeuvre that would be misclassified cannot be performed on this track.

**Status.** Active.

### 2.2 Figure eight counts laps by gates, not by distance

**Question.** How is a lap defined on a track that crosses itself?

**Scope.** Figure eight only. The gate rule exists because that track crosses itself.

**Method.** Event-sequence tests plus a headless race run with a trained model.

**Data.** A full figure eight requires collecting both gate points and then crossing the start line once: 3,500 points. A single loop, which holds only one gate, scores 2,100 points, or 60 percent of a full lap. Crossing the line with no gate scores nothing. The start line sits on one loop only, so the other loop cannot earn single-loop credit. A trained model that ran 21 single loops and no full eights scored consistently under this rule.

**Result.** The 60 percent value sits just above the break-even ratio of 0.4997, where a single loop and a full figure eight pay the same per pixel. Below that value, taking the long way round is always better.

**Status.** Active. The shortcut reward is one line in the track module.

### 2.3 Race laps are decoupled from training fitness

**Question.** Does changing how a race counts laps affect how a model is trained?

**Scope.** All tracks at the code level. The numeric example is from the figure eight.

**Method.** Code path inspection plus a before-and-after regression run.

**Data.** The lap counter used by the race and the HUD is read only by the game loop. Training evaluates genomes through the fitness function and never reads the lap counter. Changing the race rule left the fitness of a full honest lap unchanged at 27,302.7, and a five-generation training smoke test was bit-for-bit identical before and after.

**Result.** Race rules can be tuned for a fair player experience without retraining a model.

**Status.** Active. Check that the lap counter and the fitness function stay separate.

### 2.4 The only real shortcut is corner cutting

**Question.** Can a car gain by cutting across the crossing point of the figure eight?

**Scope.** Figure eight only.

**Method.** Geometric enumeration of 9,366 legal tangent lines, followed by a controller that drove the cut under collision physics and sensor noise.

**Data.** At the crossing point the entering and leaving arms are collinear, so no distance is saved there; the best single cut in that area saved 12 pixels. The only useful shortcut is cutting inside a bend. Sixteen pixels of inside cut, the physical limit given the road width and car half width, improved the score by 14 percent, from 27,319 to 31,203. The gain is a step, not a slope: 6 pixels gave 120 points, 8 pixels jumped by 3,668. Steering noise up to 0.20 had no effect on the gain, and the two racing lines were clearly distinguishable by the sensors.

**Result.** The shortcut is legal and repeatable, but it is an optimization that comes after a driver can already complete several laps. Trying to cut before that point brings the car closer to the wall it is still learning to avoid, and a collision costs 27,000 points.

**Status.** Active.

### 2.5 A run's final strategy is a basin, not a smooth curve

**Question.** Why does a population that is running full laps not discover the shortcut, and vice versa?

**Scope.** Figure eight only.

**Method.** Six seeds tracked for 150 generations, recording champion fitness, population mean, gate credits, and shortcut credits each generation.

**Data.** Five of six seeds settled in the shortcut basin with a best fitness between 33.8k and 35.2k; one seed never learned to complete a loop. Switching between basins did occur, but only through a population collapse followed by an extinction reset, never by gradual mutation. A stable population kept its strategy. At the moment of a switch, full-lap fitness was around 10k to 15k, well below the shortcut basin's 34k, so selection pushed back toward the shortcut once it existed.

**Result.** The two strategies are separated by a single decision at the crossing point, and a half-finished turn hits the wall rather than producing an intermediate score. The project's analysis figure plots these trajectories with the final basin marked for each seed.

**Status.** Active. Do not assume a population that lacks a strategy cannot express it; check whether it is stable first.

### 2.6 Every track has its own validated start grid

**Question.** Can one shared start-grid function place 30 cars safely on all four tracks?

**Scope.** All four tracks. Each grid was validated separately.

**Method.** Static collision scan of every start slot, followed by a short real training run on each track.

**Data.** The shared grid placed 15 of 31 start slots inside a wall on the trioval and 4 of 31 on the ring. Replacing it with lateral slot tables brought all four tracks to 0 of 31 collisions, including the showcase slot. The first two slots were kept pixel-identical to their old positions so player starts and race fairness did not change. The figure eight initially needed a different treatment because its start line sits on a mirror-symmetric section, and its grid now uses five lateral slots with all 30 cars on the line.

**Result.** A grid that works on one track does not transfer to another, especially when the start line sits near a screen edge or a crossing.

**Status.** Active. Validate spawn positions per track after any geometry change.

### 2.7 Lane offset compensation differs by track

**Question.** Does the outside car start with a path-length advantage?

**Scope.** All four tracks. The cancellation result is specific to the figure eight geometry.

**Method.** Track-length integration over offset lanes and a local measurement over the first 300 pixels.

**Data.** Over a full lap, the ring, trioval, and spline each give a 88-pixel difference between offset lanes, equal to 2 pi times the offset. The figure eight gives an exact zero difference because its two loops turn in opposite directions and the signed angles cancel. Near the start line the differences are ring plus 14.7, trioval minus 9.5, spline minus 0.6, and figure eight minus 35.4 pixels.

**Result.** The figure eight should not receive a start offset: compensating for a difference that cancels over a full lap would introduce a bias instead of removing one.

**Status.** Active.

---

## 3. Engineering traps

### 3.1 Saving a model changes the training run

**Question.** Does writing a checkpoint have any effect on evolution?

**Scope.** All four tracks for the guard. The divergence traces were measured on spline.

**Method.** Same script, same seed, no initial file, with the single variable being whether the model was written to disk. A follow-up probe separated in-memory serialization, genome-only writes, and full-config writes.

**Data.** Two seeds diverged at generation 12 and finished in opposite states: 19,970.6 without writing versus 7,465.2 with writing for one seed, and the reverse for the other. Serializing to memory already caused divergence, while writing the genome alone did not; the effect came from serializing the config. The cause is a serialization hook in the NEAT library that advances a live node counter each time the config is pickled. The next structural mutation then received a different node identifier, shifting innovation numbering for the rest of the run.

**Result.** Saving a model was silently rewriting the evolutionary trajectory. The fix clones the counter before serialization and restores it in a finally block. After the fix, 100-generation runs with and without saving were bit-for-bit identical, and all four tracks matched across 20 generations.

**Status.** Active. This guard is shared by every track.

### 3.2 NEAT elites are passed by reference

**Question.** Is a copied elite really a copy?

**Scope.** All tracks. This is library behaviour; the example snapshot is from a spline run.

**Method.** Object identity checks during real reproduction.

**Data.** The library assigns the elite genome object directly into the next population rather than cloning it. The same object is then re-evaluated under the next generation's spawn point, so its fitness field is overwritten. A snapshot taken at generation 100 for seed 4242 read 572.6 while that generation's recorded peak was 7,549.9.

**Result.** Any stored "best" must be deep-copied as soon as it appears. Otherwise the stored object is the live one and its scalar fields drift. The genome structure and weights remain correct, so held-out evaluation of such a snapshot is still valid; only the fitness number is stale.

**Status.** Active.

### 3.3 A backup made after contamination is not a backup

**Question.** Restoring from backup proved the archive clean. Why was the model still broken?

**Scope.** All four tracks. The stored models from each track were checked.

**Method.** Independent quality measurement alongside file hashes.

**Data.** Three stored models had been overwritten by a diagnostic run that wrote to disk. The apparent backup had been taken after the overwrite, so its hashes matched the damaged files. Independent evaluation exposed the difference: the ring champion was a generation-one genome that survived 54 frames, against the archived generation-568 genome that ran the full 5,400 frames. Similar gaps appeared on the other two tracks.

**Result.** A hash match can only prove two files are the same, not that either is good. Verify a model by driving it and by checking the genome identifier against the expected scale.

**Status.** Active. Before any run that may write a model, record the hashes of all four files, then verify quality independently afterwards.

### 3.4 A probe can be upstream of the event it is measuring

**Question.** An instrumentation counter reported that population extinction never happened. Was that correct?

**Scope.** All tracks. This is a library lifecycle issue; the measured reset rate came from spline runs.

**Method.** Hooked the reproduction method directly and compared its call count with the earlier counter.

**Data.** The earlier counter sampled species immediately after genomes were evaluated, which is before the stagnation and reproduction steps. Extinction happens after that point, and by the next sample the population had already been rebuilt and re-speciated. The probe could not observe the event in principle. Direct instrumentation recorded one to two extinction resets per 100 generations.

**Result.** "Never observed" meant "not visible from that position", not "never happened". Check where a probe sits in the lifecycle before drawing a negative conclusion.

**Status.** Active.

### 3.5 The GUI has no fixed random seed

**Question.** Why does the same configuration succeed on one occasion and fail on another?

**Scope.** All tracks. The shared training loop has no seed; the lap figures are spline results.

**Method.** Source search for seed initialization, plus repeated runs under explicit fixed seeds.

**Data.** No seed is set in the game loop or training loop, so every launch draws a new one. Under fixed seeds, one configuration ranged from 3.55 laps to 0.07 laps across four seeds. Changing a single parameter could flip one seed from 3.55 to 0.05, so there is no intrinsically bad seed.

**Result.** On-screen scores are not comparable across sessions. A fixed seed adds reproducibility; it does not change expected performance.

**Status.** Active. Use fixed seeds for comparisons, and expect the live build to vary.

### 3.6 Never run multiple seeds in parallel against a shared checkpoint

**Question.** Can several training runs share the same model file?

**Scope.** All tracks. Any run that writes the same checkpoint is affected.

**Method.** Controlled comparison of parallel and serial batches.

**Data.** Parallel runs overwrote a common checkpoint file and produced a false pattern of four successes out of four. Re-running the same configurations serially with isolated checkpoints removed the pattern entirely.

**Result.** A shared writable file couples runs that are supposed to be independent.

**Status.** Do not change. Keep comparison runs serial, or give each run its own output path.

### 3.7 Before changing a parameter, confirm the window is real

**Question.** Why did a full evening of configuration comparisons lead to a set of conclusions that all turned out to be wrong?

**Scope.** Spline in origin. The lesson applies whenever a test budget is shorter than the behaviour under study.

**Method.** Post-hoc check of where the comparison cut-off sat relative to the behaviour being measured.

**Data.** The training loop has no generation limit; the 100-generation cut-off existed only in the test harness. Breakthroughs occurred between generation 90 and 150, so the cut-off sat on the edge of the region under study.

**Result.** Every conclusion drawn at that boundary, including failure rates and plateau claims, was an artifact. Ask whether a budget is a product constraint or a testing parameter before comparing anything against it.

**Status.** Active.

### 3.8 Resources resolve from the module, not the working directory

**Question.** Does launching the game from the repository root load the same assets as launching it from the source directory?

**Scope.** All tracks. Asset resolution is repository-level.

**Method.** Same-process A/B test: measure with the path resolver, then disable it and measure again.

**Data.** From the repository root, sprite loading and model loading worked in 4 of 4 checks with the resolver and 0 of 4 without it. Image bytes were identical under both working directories after the fix.

**Result.** Assets and models are anchored to the source directory, with the current working directory taking priority when a file is present there.

**Status.** Active. The comparison method is more convincing than a single successful launch, because it shows the fix is what made the difference.

### 3.9 Comment-only and dead-code edits are verified against artifacts

**Question.** How can a change that is supposed to alter nothing be shown to alter nothing?

**Scope.** Repository-wide.

**Method.** Different checks for different kinds of edit. For comment and docstring edits, compare the token stream with comments and strings removed, and compare abstract syntax trees after stripping docstrings. For dead-code deletion, archive the removed functions first, then run the sound generator before and after and compare MD5 hashes of every output file.

**Data.** Token streams and stripped syntax trees matched across all source files after the comment pass. The five generated WAV files were byte-identical after two functions and a third helper were removed, reducing that file from 344 to 175 lines.

**Result.** A successful build is not evidence of no behaviour change. Compare a structural or artifact-level invariant instead.

**Status.** Active.

### 3.10 Text edits on CRLF files need a byte-level check

**Question.** A patch tool reported success but the file was unchanged. Why?

**Scope.** Repository-wide.

**Method.** Byte inspection and a post-edit grep.

**Data.** Several source files use CRLF line endings. A patch that searched for LF-terminated anchors reported success without writing. Applying the same change through a script that preserves line endings worked, with an assertion on the anchor before writing.

**Result.** For those files, patch through a script that reads and writes with newline translation disabled, assert the anchor exists exactly once, and grep afterwards to confirm.

**Status.** Active.

---

## 4. Audio

### 4.1 Five one-shot effects, no loop

**Question.** What audio does the game actually play?

**Scope.** All tracks and game modes. Audio is shared across the game.

**Method.** Source inspection and a scripted audio test covering countdown, race start, collision, and win states.

**Data.** Five generated one-shots: ready, go, crash, engine start, and victory. There is no continuous driving sound. The countdown tones are 440 Hz and 880 Hz. The start sound lasts 1.10 seconds and fades out with a raised cosine over its final 0.45 seconds, reaching zero at the last sample. Victory is an ascending arpeggio of 0.95 seconds.

**Result.** A small fixed set of one-shots was easier to make correct than a continuous loop.

**Status.** Active.

### 4.2 A collision takes over immediately

**Question.** What happens if the player crashes while the start sound is still playing?

**Scope.** All tracks and game modes.

**Method.** Scripted state sequence with a dummy audio driver, checking which sound occupies each channel.

**Data.** Playing a collision stops the start sound before starting the explosion, and the explosion uses a reserved channel so it cannot be dropped when all other channels are busy. The stop routine checks that the channel still holds the expected sound object before cutting it, because channels are recycled.

**Result.** The explosion is never mixed with the start sound or with an engine tail.

**Status.** Active.

### 4.3 The start sound fires on the race transition

**Question.** Why is the start sound not played when the GO text appears?

**Scope.** All tracks and game modes.

**Method.** Frame-by-frame state logging through countdown and into the race.

**Data.** The GO text appears half a second before the race state begins. Triggering on the text overlapped the two sounds. The trigger was moved to the rising edge into the running state, and the audio update was moved after the countdown overlay so the state is final when the edge is tested.

**Result.** One start sound per race, with no overlap.

**Status.** Active.

### 4.4 The continuous driving sound was removed

**Question.** Six versions of a driving sound were built. Why is there none in the final build?

**Scope.** All tracks and game modes.

**Method.** Iterative listening tests with spectrum measurements and a seam check for looped clips.

**Data.** The variants covered a harmonic engine, a midrange engine, road noise, a layered sports-car sound, a synthesized tire sound, and two cuts from a reference recording. Each failed on timbre or on the loop seam. A recurring issue was energy below the response limit of small speakers: one version put 85 percent of its energy under 160 Hz and was inaudible.

**Result.** A continuous background sound is hard to get right, and repeated revisions did not converge. The feature was removed. The synthesis recipes were archived rather than left as unreachable code.

**Status.** Deprecated. The start, collision, and victory effects remain.

---

## 5. Reading the stored values

**Scope.** All four tracks.

Recorded fitness values in this project can be overwritten by a later GUI training run. Before quoting a number in documentation, load the current checkpoint in a clean process and read its actual fitness. Values quoted here are the measured results of the experiments described above, not a guarantee of the current on-disk file.

A checkpoint must also load in a process that has no compatibility shims. A model saved by a script that defined a helper class in its main module will fail to load anywhere else. Verify with a clean import before replacing a stored model.
