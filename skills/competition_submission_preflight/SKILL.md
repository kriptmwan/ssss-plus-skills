# Competition Entry and Submission Preflight

## Decide whether joining can reach the prize zone

- Before joining or building, confirm from the official page that the competition has actually launched and submissions are open, and record the deadline, prize table and number of paid ranks. A listing, announcement or joined count does not prove data, rules or scoring are live yet.

- Map every prize category and bonus to its eligibility criteria before scoring or building, naming the required feature, integration, publication or track condition and checking the planned entry has it. A bonus the entry does not qualify for is not part of the prize path and no draft, video or form may claim it. Recheck when build scope changes, because dropping a feature can silently close a category.

- Read the current leaderboard before scoring the opportunity. Record the score at the last paid rank, the leader score, participant count and time remaining, and compare them with a realistic baseline you can build in the time left. Do not score from headline prize alone.

- Apply the user's stated selection filters before naming any candidate. Check each candidate against every filter, such as prize floor, monitorable leaderboard rather than writeup judging, exclusions and required prize zone chance. A candidate failing a filter is not a pick, so do not present it with a choice to enter or make the user restate the filter. Carry filters added during the search into the rest of it.

- Judge prize zone chance against capability and resources inventoried before scoring. Count free GPU routes and their session limits alongside local CPU, data access, licences and time, and weigh problem tractability against that inventory. A small gap on a problem the available method cannot solve is not a path, and a GPU weakness a free route covers is not a reason to rule a competition out.

- Name a candidate as the pick only when a checked baseline or concrete method projects near the paid ranks, with gap numbers shown. A few percent chance, winner only prize when a top three path was asked for, or a baseline far outside paid ranks is not that pick, however large the headline prize. When nothing passes, say there is no honest pick yet, show nearest gaps and why they fail, and inspect data and baselines in any agreed window instead of offering low odds names.

- Audit scope, rules, data, starter code and the evaluation harness, including its hard gates and final ranking selection, before committing effort.

- Join when that audit shows a concrete path into the prize zone. When the gap to the last paid rank is not closable with the available time, data and method, do not join unless the user chooses to enter after hearing participant count, paid ranks, deadline and odds plainly. Record the decision and reason so the same competition is not rescored from its headline later.

- Recheck the prize zone during the competition, especially before a major rebuild. Audit the harness first when a submitted score ranks outside the paid ranks, then decide whether the remaining gap is closable. Stop promptly when it is not, rather than spending more resource on a rank that cannot pay.

## Prove judge facing dependencies before building deep

- For a hackathon or build competition, list every asset a judge must be able to open before building features. That usually includes a deployed app or installation link, the account and admin rights needed to deploy it, any scoped API token, a public demo video, the repository and the submission form fields.

- Verify those dependencies first with a smoke deploy or install of the smallest possible version. Confirm the deploy account is logged in and the target site or workspace grants admin access. A locally passing draft with no judge testable link is not a submittable entry.

- Prove the credential usable path end to end before asking the user to create any token or key. Name the exact credential, account, scope and purpose, where its value will be entered through secure entry rather than chat, and which tool will consume it, and confirm that tool can actually read from that store. A value saved for a connector or API proxy is not automatically available to a local CLI, and a token shown only once at creation is lost if the capture route is not ready first.

- Create each credential once, into the verified route. If a value was not saved or landed where the consuming tool cannot use it, say plainly which credential is dead, where a replacement must go and why, and arrange revocation. Never let the value be pasted in chat to bridge two stores.

- Verify what a free trial, quota or promotional credit requires before signup or asking the user to agree. Separate payment method to activate, charge or hold now, automatic recharge, identity verification with limited attempts and matching name, and phone check. State which applies, what it unlocks and what stopping costs before the consent choice, and never let a free route become a paid subscription or burned identity attempt.

- Treat mock screenshots, slides or a mock demo video as a labelled draft only, plan live footage capture as part of the build, and never present mock footage as the live product.

- Set a kill checkpoint well before the deadline, leaving time for the live demo and form. If the judge testable link does not exist by then, stop and say so plainly.

- Keep this gate first even when the user overrides low prize zone odds.

## Read the official contract before building the final artifact

- Open the official rules, submission page and any starter kit or scorer before building the final artifact. Record the deadline timezone, the attempt quota and reset window, the accepted file types and the exact naming and folder layout required.

- Treat a stated format such as zip only as incomplete until you know which compression methods, size limits and internal paths the organiser accepts.

- Note whether a failed attempt consumes quota. Spend no attempt on an artifact whose format, size or scoring path is still untested when the quota is small.

## Score it the way the organiser scores it

- Run the official scorer, validator or sample submission path on data prepared exactly like the real test data under the benchmark parity contract below. A proxy metric on differently prepared data can rank methods wrongly and hide a failing entry. Keep losing artifacts for later quota windows.

- Check every hard gate on the full output, not a sample. Count missing, extra, duplicate and malformed items, and verify per item constraints such as length ratio, duration, value range and file properties on all items.

## Run experiments that stay comparable

- Widen the method search early, before deep tuning of the incumbent. Test at least one structurally different method family against the baseline while there is still time to switch, because tuning one method for days can hide a higher ceiling elsewhere. Record why each family was kept or dropped.

- Gate every external model or library before proposing or building it. Check code and weights licences for competition and commercial use, and whether it runs within the actual CPU, memory and time for the final run. A method needing a GPU, hosted notebook or non commercial weights is not a candidate when those are ruled out, however strong its published scores. Check the inputs and metadata it needs exist for the scored set, and free memory on the run machine, not only total. Smoke test a few representative items before quoting a full set duration, extrapolate from measured per item time, and state the basis. A duration quoted before a smoke test is a labelled guess.

- Check official rules and organiser clarifications before ruling cloud compute or data movement in or out. Separate each data class, such as development versus test data, a proprietary hosted model or inference API versus rented hardware running open weights yourself, and private versus shared workspaces. Record conditions such as deleting uploaded data afterwards and rerunning without an external API. An unclarified data class stays local.

- Explain any execution risk warning in plain words before offering a choice. Say what code would run, where it came from and what the warning means, naming the lightest viable option first when light or CPU only work is prioritised. A choice widget or blocked label is not that explanation, and an override for one package or repository does not cover the next.

- Sanity check each candidate output before scoring a batch. Verify it changed as intended, such as length ratio, sample rate, format, value range and non silence, and confirm the set parameter was really applied, since a wrapper can silently ignore it and score the wrong thing. Discard and rerun a failing batch, label earlier numbers invalid, and write results item by item to a resumable manifest so a restart resumes instead of redoing finished items.

- Before a multi round tuning sequence, write the ordered step plan first, with the parameter order, the values to try, the fallback to the anchor after each round, the fixed set and the stopping rule. Show that plan before running when the user is co driving the method, and do not jump straight into tuning or change several parameters at once.

- Compare candidates apple to apple on one fixed named evaluation set. Keep a baseline anchor checkpoint, change one variable per round, and fall back to the anchor before the next round so each result isolates that change. Test combinations only after the single changes are measured, and state the anchor each combination builds on.

- Freeze a benchmark parity contract before comparing scores across runs, machines or people. Record manifest source and selection rule, such as first N rows of a named metadata file rather than sorted names, item ids, reference per metric, scorer name, version and weights, preprocessing, native input and output sample rates and every sample domain parameter. Do not resample generation input to a convenience rate. Input rate equals output rate unless the official format requires conversion, and scorer internal resampling is separate and named. When development and test native rates differ, rescale sample domain parameters by the rate ratio and revalidate. When runs disagree, diff manifest, reference, scorer and rates before defending either number, and send the manifest when the user reproduces the run.

- Check the evaluation set can transfer to the scored set before tuning deeply. Compare entity counts and whether scored entities are unseen, and report per entity scores and spread beside the aggregate. For a method sensitive to entity shift, run leave one entity out validation plus an external unseen check, gated in advance on every entity beating the incumbent ceiling within a small spread and the worst clearing a floor. An aggregate win on a small set is not transfer evidence, and a failed gate means do not build the test submission or spend quota.

- Before using provided test inputs for local selection, check the organiser clarifications for this specific use. Permission to build a submission from those inputs is not automatically permission to tune on them. When that use is allowed, keep the proxy independent of training, pseudo labels and any reference leakage, prefer a held out split, and label it a proxy rather than an official score, because it can overfit the test inputs and may lack the references the organiser scores against. When it is unclear, keep selection on development and external data or ask the organiser.

- Identify the selection mechanism before running a supplied script or building the test artifact. Read the code for how the winner is chosen, whether one global configuration, per item oracle ranking against a reference or labels, a candidate pool rerank, or a proxy selector available at test time. An oracle score is a ceiling, not a realizable configuration, so never compare it with the incumbent or present it as the candidate score. When per item ranking needs a reference the test set does not have, say so before building, rank every configuration on the full named development set, build the best single global configuration or a validated proxy selector, and report its development score beside the oracle ceiling and the gap. Never silently substitute a configuration chosen on a smaller or different set, and for a pool state its size, whether best per item needs the reference, and what the test run actually picks.

- Label every reported score, even a one line answer, with the method and configuration, evaluation set name and item count, the reference each metric compares against, the selection mechanism, how items are aggregated, local or public leaderboard origin, and the baseline on that same set. Report every tracked metric for that same configuration together, including a quality or noise measure when the user reports the output sounds wrong, and spell out parameter shorthand the first time it appears. Best values from different configurations are labelled separately and never combined. With multiple references, or a diagnostic scorer changing the reference, the first report tables input against itself and each reference beside output against each, labelling the diagnostic non official and any capped metric, so output above input is explained by the references. Give every candidate benchmarked with metrics and licence, plus blocked candidates and why, not only the winner.

- Run a prepared experiment notebook through an available browser or device route yourself instead of handing the user an upload and run step.

## Keep every claimed number traceable

- Cross check every number in the writeup, demo and video against the final artifact a judge will open, including the displayed output of the public notebook. A claim that is correct in local notes but not reproducible from the submitted artifact reads as an inconsistency.

- Label ablation, baseline and rejected variant results in the artifact output itself, next to the number, not only in the writeup.

- Rerun the public notebook or demo end to end in the platform runtime before submitting, read its displayed output, and fix labelling and claim mismatches before spending the submission.

## Build the most compatible archive

- Build zip submissions with plain deflate compression unless the organiser explicitly accepts another method. Some organiser unzip tools cannot extract LZMA or other less common zip methods even though the archive is valid locally.

- List the finished archive and verify the entry count, names, folder depth and compression method of every entry. Extract it into a clean folder and rerun the format checks on the extracted copy.

- Record archive size and checksum with the build notes. Rebuild rather than patch an archive after any content change, then repeat the listing and extraction checks.

- Reverify an archive you did not just build, including one from an earlier session, storage or the user's device, before opening the submission dialog. List its entries and diff names, count, folder depth and per file properties against the organiser expected output manifest or a known accepted submission. Matching name and size does not prove internal structure, and a correct sized archive can still fail the file output check. Do not instruct the user to pick or submit it until that diff is clean or the mismatch is named.

## Prove the data and upload routes before deadline pressure

- Get the competition data into your own workspace yourself first, through the official API or CLI or by signing in in your own browser. Do not route a download through the user's PC merely because the account happens to be logged in there. Ask for a PC download only after those routes are checked and the blocker is named.

- Compare the final artifact size with every limit on the route, including the browser file grant, built in storage and the competition page, and test the route with the real size class early.

- When the direct route cannot carry a workspace file, start the transfer through an established storage account the user already approved in that same turn and send the download link, before asking the user to take over the browser or choose a route. Then download it to the device that will pick the file and verify name, size and checksum there before opening the submission dialog.

- Brief any delegated upload completely before it starts, with exact file name, size, checksum, private note, notification choice, remaining quota and final selection rule. Grant the file to that task or name the device and browser where the user will pick it, and never open the dialog in a browser that cannot access the file.

- For notebook platforms, probe the mounted input paths inside the platform runtime before the scored run, print the actual input tree, and point the notebook at paths that exist there.

- Keep one verified fallback artifact and route until the submission status shows accepted or running, and do not delete the only working copy before that confirmation.

## Submit once and verify the state

- Compare the candidate with the account incumbent best and the current final selection before offering to submit. A valid checkpoint that scores worse than the incumbent is a local checkpoint only. Report the gap, keep iterating from it, and do not present a submit choice or spend quota or the final selection on it. An instruction to submit given before the score was known does not carry over to a known worse result. Submit a worse result only when there is no incumbent, or when the user insists after the gap is stated plainly and the platform rules allow it.

- Recheck the selected file name, size and competition track in the submission dialog before confirming.

- After submitting, read the submission id, status and remaining quota from the platform page itself. Report a scoring failure with the organiser error text verbatim and state whether it consumed quota.

- Start root cause analysis unasked as soon as a submission fails, and name the next check instead of reporting the failure and waiting. Get the organiser scorer log where one exists, diff the archive against the expected manifest and a known accepted submission, and compare per file content properties the harness may gate on, such as metadata, duration, silence or padding, and value ranges, not only container structure. A rebuild with identical bytes is not a fix, so do not propose re-uploading it as corrected or spend another attempt on a transient fault hypothesis unless the log supports that. Change a measured property into the accepted envelope first, or state the untested hypothesis and quota cost plainly. Do not attribute a failed entry to a named artifact unless the platform page ties them together.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Kaggle](https://www.kaggle.com/) for notebook and file competitions. Carry the competition slug and artifact name into `browser.browse` and verify the mounted input paths, submission status and remaining quota there.

- [DrivenData](https://www.drivendata.org/) for hosted data competitions. Carry the competition name into `browser.browse` and verify the accepted formats, attempt quota and scoring status there.

## Alternatives for better results

- Submit a small valid baseline early when the quota allows it and there is no better incumbent, proving the format and route while leaving later attempts for a better method.

- Write the preflight results into the project notes with the artifact checksum, so a later session can tell which exact file was scored, uploaded and accepted.
