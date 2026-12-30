# Speed Speed Revolution: training programs (V5)

V5 uses independently designed, rule-based programs. The names describe training objectives; the workouts and thresholds are not The Stack's proprietary prescriptions or validated diagnoses. Speed readings alone do not establish strength, arm limitations, or a force-velocity curve. In particular, a 325g trainer is not assumed to have greater inertia than a driver.

## Baseline and program selection

The app stays in baseline until **two sessions** each contain at least 10 recorded swings with each trainer and five final driver swings. Historical imports count. The baseline uses one set per trainer, light → medium → heavy.

After baseline, the golfer's primary goal leads the ranking: maximum driver speed favors Neural Drive; force-production work favors Heavy Hitter; speed and strength favor Full Speed Spectrum; maintenance favors Cruiser; and an introduction favors Foundation. Experience, maximum-intent difficulty, control of the heavy trainer, strength-training background, season, and available time provide smaller adjustments. A program receives a small additional ranking point if at least two completed, rested assessments for that program show driver improvement. The golfer may select any available program instead of the recommendation.

The arm concern field records the golfer's own observation. Lead-arm, trail-arm, and advanced dynamic programs remain unavailable until the equipment and measurement setup support them.

## Programs and workouts

Each block has **12 completed sessions**. Every workout includes a movement warm-up, easy driver swings, five full-speed pre-training driver swings, the prescribed trainer sets, and five final driver swings. Minimum recovery is listed below; a longer user setting takes precedence. Each weight and number is one set, e.g. `L5` means five swings with the light trainer. M is medium and H is heavy.

| Program | Purpose | Starting trainer sets | Minimum recovery |
| --- | --- | --- | --- |
| Foundation | Balanced introduction | L5, M5, H5, L4 | 25 sec; 30 sec for H |
| Full Speed Spectrum | Alternating loading conditions | H4, L4, M4, H4, L4 | 35 sec for H; 30 sec otherwise |
| Heavy Hitter | Greater emphasis on the heavy trainer | M4, H5, L4, H5, H4 | 55 sec for H; 35 sec otherwise |
| Neural Drive | Lighter, maximum-intent work | L5, M4, L5, L4 | 50 sec for L and M |
| Cruiser | Short maintenance format | L4, M4, H4; short option omits M | 35 sec for H; 30 sec otherwise |
| Flex | Golfer-selected focus | Mixed: L5, H5, M5, L4; heavier: M4, H5, L4, H5; lighter: L5, M4, L5, L4 | 30–40 sec depending on the set |

The app displays the actual sets before a workout. Longer rests are deliberate: the goal is quality, not conditioning.

## Progression

For each new workout, the app compares the top-three average for each trainer represented by at least three swings in **both of the previous two completed workouts in the same block**. It averages those per-trainer changes and chooses one outcome:

- **Progress:** the average change is at least +0.5 mph and no individual trainer dropped by more than 1.5 mph. Add one swing to selected sets.
- **Regress:** the average change is at most −2 mph, or any individual trainer dropped by at least 3 mph. Remove one swing from selected sets.
- **Maintain:** results are mixed, similar, or insufficient. Repeat the current level. Cruiser always maintains its planned volume.

These are exploratory, fixed rules; a change in speed can have several causes. Progression levels range from one swing below the original selected-set prescription to two swings above it, with at least three swings per set. Thus **+2 is relative to the original**, not two extra swings on top of a previous increase. Readiness can temporarily reduce the resulting workout further without changing the saved progression level.

## Readiness and adaptation

Before training, the golfer reports feeling ready, tired, or poorly recovered. The app also considers the time since the latest historical swing, recent weighted-set drop-off, and—when there are at least **four completed, rested four-configuration assessments**—the current pre-driver top-three average relative to the driver assessment mean and variability. The comparison flags a reading more than the greater of 2 mph or two standard deviations below that mean; it is an exploratory rule, not a medical assessment. Fewer than four assessments leave this personalized comparison inactive. A low reading can reflect technique, measurement variation, or an off day as well as recovery.

- **Normal:** use the program's planned sets.
- **Reduced volume:** if the golfer reports being tired, or both the current pre-driver reading is below the rested range and the last two usable sessions each show at least 3 mph average weighted-set drop-off. Remove one swing from each set, with a minimum of three.
- **Recovery-oriented:** if the most recent recorded swing was less than 24 hours ago, use 60% of the planned swings per set, rounded up, with a minimum of three. The app suggests considering a later workout.
- **Reschedule recommended:** if the golfer reports poor recovery. If they proceed, the same shorter sets are offered.

The app changes set volume for these conditions; it does not simultaneously change the program's load order or prescribed rest. Drop-off compares the first and last three readings in sets of at least six swings, averaged across the trainer configurations with eligible sets. A usable session has at least three readings per trainer and three final driver readings; the profile uses up to four recent usable sessions.

## Separate assessments and block completion

After workouts **6 and 12**, the next session is a separate assessment rather than another workout. The golfer confirms being rested and the latest prior recorded swing must be at least 48 hours earlier. Each assessment uses the same guided movement warm-up and five easy driver swings, followed by:

| Configuration | Measured swings |
| --- | ---: |
| Full-speed driver | 5 |
| Light 240g | 5 |
| Medium 275g | 5 |
| Heavy 325g | 5 |

The assessment prescribes at least 45 seconds between measured swings and 60 seconds between phases; longer user settings take precedence and the planned recovery is saved. Skipping a phase or recovery makes the assessment incomplete, and it must be repeated. An assessment is saved separately and does not count as a completed workout or contribute to workout progression and volume.

Analysis displays the best-three average for all four configurations and compares assessments within the same block. Older driver-only checks do not qualify as four-configuration assessments. Immediate pre/post driver differences in workouts remain separate observations, since fatigue or temporary potentiation can affect them. After the final assessment, review the results and explicitly start a new block to repeat or choose a different program. A skipped phase or incomplete prescribed set prevents a workout from advancing the block, though the session remains saved.

Program choice, set prescription, completed-step status, and progress-check results are saved with sessions and included in history snapshots. The app continues a selected block after restart or history import.
