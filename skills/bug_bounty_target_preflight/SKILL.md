# Opportunity and Bug Bounty Preflight

## Verify every required entry action before scoring

- For a giveaway, instant entry or any opportunity entered through an action chain, list every mandatory entry action from the entry page itself before scoring it. Headline prize and participant count say nothing about whether entry is actually completable.

- Separate mandatory actions from optional bonus actions. Mandatory social follows, posts, comments or shares, third party signups or logins, app installs, wallet connections and referral steps each count as a gate, not as a detail to discover mid entry.

- Check each mandatory action against the accounts and tools actually available and the constraints the user has stated for that kind of opportunity. An action the available connector cannot perform, or one the user has ruled out, makes the entry a no go regardless of prize.

- Score only entries whose full mandatory chain is completable end to end. Do not start an entry, ask for login details or report a high score and then find the blocking action, and do not offer a manual workaround for a ruled out action as if it removed the gate.

- Treat creating or signing in to an account on the entry platform itself as a mandatory action. Confirm before scoring whether entry is truly email only or needs a platform account, a linked social account or a new signup with personal details, because that gate often appears only after the first form is submitted.

- Treat a mandatory chain you have not seen on the live entry widget as unresolved, never as clean. Wording such as no ruled out action seen, verify at entry does not support a score, a recommendation or starting the entry.

- When you delegate a sweep or an entry, put the ruled out actions and mandatory chain requirement in the brief, and reject a handoff scoring an entry without its mandatory and optional actions and which tool performs each mandatory one. A delegated score is not a preflight verdict.

- Never ask the user for a date of birth, phone number or similar personal detail in chat so you can relay it into an entry form. Have the user type it into the form directly, and stop the entry when that is not possible.

## Verify the program before hunting

- When the user has designated a master gate or specification for bounty work and retired an earlier gate, apply the designated gate as controlling. Use this skill only for checks that gate does not cover, and do not resurrect the retired gate or present its verdict as the decision.

- Read the official program page and every linked policy, scope, reward, eligibility and disclosure document before creating an account or testing an asset.

- Confirm on the live official program page that the program is currently accepting submissions at the moment you score or recommend it. A recent listing date, a search result or an aggregator page does not prove the program is open, and a paused or closed program is a no go regardless of headline reward.

- Recheck live submission status again before substantive hunting starts when time has passed since the recommendation or the user approved the target earlier.

- Treat submission status you cannot see as unresolved, never as open. When the status sits behind the researcher's logged in platform view, get that view confirmed first, such as a screenshot of the program status line, and only then give signup or capture steps. Do not send account creation steps in the same breath as approving a target whose status is still unconfirmed.

- Confirm the researcher's own platform account can actually submit right now, including any trial report quota, submission limit, identity verification gate or account restriction. A program that is open to everyone else still cannot pay when the account that would submit has no quota left, so check that before hunting platform targets, not after a finding.

- Read the numeric remaining quota from the account or submission flow itself. A banner saying a limit was reached does not by itself prove zero submissions remain, and a remaining slot does not prove a low value report should spend it. State the exact remaining count and what kind of limit applies before ruling a platform in or out.

- Treat a recorded account state as dated evidence, not live state. When the user names a different account, or the record says paused, quota exhausted or inactive, verify the named account live before ruling the platform out or warning about duplication or suspension. Confirm signed in identity, active and identity verified status, reputation, exact quota, and older account inactivity when duplication is the concern. Until then, say the state is unverified.

- Confirm that the user's country of residence is eligible and that the reward can actually be paid through a route available to the user.

- Record the payout minimum, payment method, tax or identity verification requirement and any verified account needed before a reward can be collected.

- Apply the user's class reward floor before scoring or signup. When the planned scope is IDOR, BOLA or account takeover and the highest reward the rules assign to that class is under 500 US dollars, skip the target without registering, because the signup cost is not worth it. Do not extend that floor to other classes by analogy, and a Solidity smart contract audit under 500 US dollars still proceeds through the other gates. When a program mixes classes, score only the classes that clear their floor and name the excluded low paid class in the verdict.

- Check whether automated tools, AI assisted research, scanners or particular report classes are excluded from rewards.

- Match the planned hunt class and environment against the out of scope and known issue exclusions by name before scoring, including testnet, staging or production surfaces. State which surface is out before proposing any auth or wallet step. When only mainnet or production is in scope, prove impact on a fork or local runtime first and keep a live wallet connection or real funds as the last minimum own account demo, never the first step. When the exact pattern is excluded, do not score or hunt it.

- Treat unclear eligibility or payout terms as unresolved, not as details that will work out after a finding.

## Move fast inside documented scope and prove the submit path early

- Do not sit waiting for a clarification reply when the official program documents already name the asset and class as in scope. Start on that documented surface, send the clarification in parallel, and submit a verified in scope finding promptly through the official channel, because a fresh lane can be claimed by another researcher while clarification is pending.

- Keep speed inside the documents. An asset, method or class the documents do not clearly cover stays untouched until clarification or another official source covers it, and a user instruction to move fast does not widen scope.

- Verify the submission channel itself works before deep hunting. Confirm the form, private reporting route or published security contact is enabled and reachable, and look for recent accepted or resolved activity. A dead channel, disabled private reporting or a contact domain that cannot receive mail makes the target a no go or parked, however large the headline reward.

- Check the submission form taxonomy for the planned and candidate classes before drafting or offering a submit choice. A component being in scope does not mean every vulnerability type for it is accepted, and a form can hide the report fields for a type it rejects. Never relabel a finding into a different type to bypass that block, and note any account penalty for submitting a rejected type.

## Weigh duplicate risk and scope freshness

- Prefer programs with proven payout history and fresh or recently expanded scope over unproven programs or heavily picked scope with no new surface.

- Record the freshness signals you can verify, such as recent scope additions, recent resolved or awarded activity, published known issues and whether the surface you plan to test is new or long exposed.

- Downgrade or park a target when the only reachable surface is shallow, long exposed and likely duplicate prone, unless a specific new feature, scope addition or deeper authenticated path gives a concrete reason to expect a non duplicate finding.

- State duplicate risk plainly in the verdict so effort is not spent on a target whose realistic outcome is a duplicate closure with no payout.

## Check identity and account costs

- Determine exactly how many test accounts the planned tests need and whether the program permits that number and account type.

- Verify whether plus addressing, aliases or subdomains create genuinely distinct accounts before relying on them for cross account tests.

- Check for phone, government identity, institutional, business, paid plan or regional account requirements before investing hunt time.

- Identify any step that would consume a one time identity verification slot, submission credit, stake or other scarce resource.

- Ask for explicit approval naming that cost before spending identity capacity, credits or money on a speculative target.

## Prove the account can finish onboarding before scoring signup

- Treat account creation and a usable account as different states. Map the mandatory steps after signup before scoring the target or offering a signup choice, including phone verification and which country numbers it accepts, validation through a social or professional profile, connecting an external advertising, business or cloud account, connecting a wallet, adding a payment method, joining a workspace, and any bot or region block on the signup route itself.

- Check those gates from official help, the public signup flow and program documents as far as they can be seen without creating the account. An unseen gate is unresolved, not absent, so label the score conditional on activation and name the unknown gate.

- Park the target before signup when a mandatory onboarding step needs an account, profile, wallet, phone number or payment method the user does not have or has ruled out, or when it would connect a real external account just to reach the test surface. Discovering that gate after the account is created burns the signup and the identity attached to it for no testable surface.

- Check saved logins and prior records for an existing account on the target service before offering a fresh signup, and confirm whether that account is still usable. Offering signup for a service the user already has an account on wastes a round and can create a duplicate account problem.

## Check access constraints

- Record required researcher identifiers such as a special email alias, username format or User-Agent value before the first account or request.

- Confirm that the available browser or client can actually send every required identifier and complete protected code entry steps.

- Test reachability from the intended environment before building a hunt around it and distinguish an IP or bot challenge block from a target failure.

- Check whether authenticated testing is possible with the account tier available and whether key actions remain gated behind verification the user cannot complete.

- Match the test setup roles to the planned hunt class before installing or hunting. Cross user access control, credential leak to a viewer and approval or publishing classes need at least two distinct identities with different privilege, such as an admin plus a non admin member or viewer. A single admin tenant can neither prove nor clear those classes, so classify the target conditional, state that limitation in the verdict before effort, and either provision the second identity first or limit the hunt and the score to classes one identity can actually prove, such as output encoding or fetching of public content.

- Do not run serial app or plugin hunts in the same single identity setup expecting access control coverage. When the limitation is already known from a previous target in that setup, it is a preflight fact for the next target, not a finding to rediscover at close out.

- Stop and reassess when the only workaround would violate program rules or require credentials the user has not approved.

## Order the hunt by conclusive one account proof first

- Start from tests one owned account can prove conclusively before tests that need a second account. Mature cross account surfaces are usually already swept and their proof is slower, so they are not the first step unless the program scope or a fresh feature makes them the obvious surface.

- Use this order within what the official scope and rules allow. First parameter tampering on balance, plan, coupon, credits and checkout values. Second mass assignment of role, verified, quota, plan or credits fields on register and update. Third own account auth flaws such as reset token reuse or expiry, measured one time code rate limiting, and email change without password or old email confirmation. Fourth stored cross site scripting in fresh features such as profile names, comments, file names and imports. Last broken object level authorization, and then mainly in new features such as export, invoice, presigned URL and bulk endpoints.

- Record the baseline state before each change, such as balance, plan, quota, role and verified status, and change one variable at a time. A success status alone is not proof. The changed state must persist after refresh or relogin and be usable, and a server recalculation, ignored extra field or rollback after refresh kills that line at once.

- Skip a step the scope excludes, the account tier cannot reach, or the rules forbid, and record why. The order is a starting sequence, not permission to widen scope or to repeat a class the program has already ruled out.

## Verify a candidate can actually be paid before presenting it

- Recheck scope at candidate level, not only at target level. Match the exact bug class, minimum role or authentication level needed to trigger it, and demonstrated impact against the program exclusions and the reward tier that pays for that combination. A class that is in scope for an unauthenticated attacker can be excluded for a privileged role, and the reverse can also apply.

- Never quote the headline or maximum reward as the candidate value. State the reward the rules assign to this class, role and impact, or say plainly that the paid tier is unverified. When the exact combination is excluded, kill the candidate before drafting, scoring or offering a submit choice.

- Check the configuration the impact needs against the default and typical deployment before presenting the candidate. An exposure that only appears after an administrator enables a non default option, or only on an atypical hosting or server setup, is commonly ruled out of scope or unpaid even when the code flaw is real. Reproduce on default settings in a typical setup, or state plainly that the candidate depends on a non default configuration and treat its paid severity as unverified until the program rules say otherwise. Do not resubmit the same flaw after a rejection on that ground.

- Falsify the candidate against intended behaviour before drafting it or offering a submit choice. Search the exact behaviour, not only the class, in known issues, disclosed and rewarded lists, official help and product docs, and public feedback. A public report of the same behaviour, or docs stating the value is unverified, trial credit may fund any paid service, or the plan change is a trial feature, kills or holds the candidate however clean the reproduction is.

- Run the cheap reverse and consistency checks that can show by design behaviour before presenting a value estimate. Change the value back, check format and uniqueness validation, and compare the other sign in route when that separates a missing password from a route with no password to ask for. Consistent two way behaviour with working validation raises by design risk and must be stated with the candidate, not discovered after a draft is ready.

- Read the trial, credit and plan docs before a resource creating or billable test meant to prove a bypass. When the docs already allow that use of trial credit or that plan switch, do not create the resource just to confirm allowed behaviour. Test only the boundary the docs state, such as a stated creation block, with explicit approval for any cost risk and immediate cleanup.

- Keep confidence, duplicate risk and paid severity as separate judgements. A novel or well proven finding can still be unpaid severity, so a single blended score must not hide that. Present the paid severity verdict with the candidate, before the user has to ask whether it is in a paid tier.

- When the user approves submission of a candidate whose paid severity is low or excluded, state that verdict plainly first, then follow the user's decision within the program rules. Approval given before that check does not substitute for the check.

## Decide and record the verdict

- Classify the target as go, conditional or no go before substantive hunting and state the evidence for each unresolved condition. End every check or audit result, including a policy only check and a finding zero close out, with an explicit continue or skip recommendation and the reason or condition that would change it. A score, status or finding count alone is ambiguous and is not a verdict.

- Score a giveaway or instant entry only when its full mandatory chain is completable, and a bug bounty target only when every gate above passes. Keep closed or skipped targets out of later recommendations unless the user names them again.

- Put the user's source and cost constraints into every sweep brief, including excluded platforms, class reward floors, free submission, no deposit, stake, paid credit or card, and any identity limit, and require the continue or skip recommendation per target. Reject a handoff that scores from headline reward without recording free submission, deposit or identity steps and proven payout. Park and record hard, paid or convoluted targets against rescoring.

- When the user names a target directly, present any blocker and its cost plainly and then follow the user's decision within the program rules.

- Recheck the verdict after account creation because onboarding gates can reveal requirements that the public program page did not state, and record the exact gate that stopped activation so later sweeps do not offer the same signup again. That recheck is a backstop, not a substitute for mapping onboarding before signup.

- Record the verdict, blockers and account state so later work does not repeat the same signup or eligibility investigation.

- Label coverage exactly when closing a hunt. Use NO_FINDING only for the surface actually tested to completion, and state desk, static or unauthenticated limits separately, such as desk NO_FINDING with authenticated coverage INCOMPLETE. Never compress an incomplete authenticated pass into a plain NO_FINDING in a terse report.

- Name the target in full with its kind in terse reports, such as the full plugin or program name plus plugin or program, so a target name that resembles an account state or limit is not read as a problem with the user's own account.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the organiser one precise question when official documents conflict, in parallel with authorised work as above.

- Prefer a target with a clear payout route and free test accounts over a larger headline reward gated by identity, region or paid access.
