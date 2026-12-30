# PC Guided Testing, Signup and Submission

## Verify the local setup before step one

- Do the work yourself first through your own browser, computer or an approved remote control route when one is available. Guide the user by hand only for the step that genuinely needs their device, account or network, and say which step that is. This applies to a guided signup, login, identity check, file submission and terminal test, not only to a capture or cross account test.

- Name the exact route for each pending task before asking for any entry, such as the user's own PC browser, your browser, or a secure entry card, and keep that route consistent across parallel tasks of the same kind. When the user chooses their PC browser for one login or submission, apply that choice to the other pending logins and submissions in the same batch instead of issuing another secure card and making them repeat the choice per site.

- When the user asks to be taught so they execute it themselves and gives an ordered list of targets, follow that list order and start with stage one of the first target. Do not answer with a theory recap instead of the first stage, and do not reprioritise or skip to a higher scored target on duplicate or value grounds alone. State a blocker or duplicate risk plainly once, then guide the listed target unless scope, safety, cost or a hard eligibility gate stops it.

- Before asking the user to agree to identity verification, a payment method, a phone check or any other consent step, say in one line what it is for, what it unlocks, what it costs or risks, and what happens if they stop. A choice widget naming the consent is not that explanation, and consent asked before the purpose is explained is not informed.

- Verify the live screen before naming its fields. Read the actual form through an available browser route or ask for a cropped screenshot of the field labels, and instruct only on fields that are really there. Do not assume a signup or verification form asks for a phone field, a date of birth field or both, and do not send the user looking for a field the live form does not have.

- Ask or check which capture tool and plan the user has before giving any steps. Confirm how many projects, browser profiles and simultaneous sessions that plan actually allows, and never assume a second project exists.

- Design each screenshot request so secrets cannot be in frame, and state that before the first screenshot. Ask for a crop to the response or single row that matters, with every token, cookie, API key, authorization header and one time code blurred or out of frame. For a form or page source inspection, ask for the field names typed as text or a crop that excludes hidden inputs and the address bar, rather than a whole developer tools panel where a cross site request forgery token, session value or checkout session sits beside the field names. When a token does appear once, change the capture method for the next step, such as closing developer tools and typing the field names, instead of repeating the same screenshot request with another blur warning.

- Name every account up front with its provider, exact username or email to use, organisation and region or endpoint when the service has them, and keep those exact labels in every later step. Never refer to a session only as the open project or the current browser, and never show a password or login card without naming which account it is for, because the user then has to ask which user it means. Check saved logins and prior records for an existing account on that service before offering a fresh signup.

- When a program requires a specific researcher alias or email format, state the exact address to sign up with and say plainly not to use a Google or other social sign in button, because that creates a different account. Naming the alias alone does not stop the social button from being used.

- Before signing up with a required researcher alias, verify live that the alias is claimed and active and where it forwards, and confirm that destination inbox can be searched. A site message saying a verification email was sent or resent is not delivery, so locate the message in the destination inbox yourself where access allows, or have the user confirm seeing it, before telling them to click its link. Never state a forwarding destination from memory.

- After one report that a verification email has not arrived or a login is invalid, stop repeating the same resend, login or check spam instruction. Diagnose one changed variable at a time, such as alias claim and forwarding state, the exact account and saved credential being used, an existing signed in session in the user's PC browser or another browser, or a reset versus skip decision, and park the lane or switch to a program allowed account route when that check does not clear it. Repeating an unchanged attempt only burns the user's rounds and can risk a lockout.

- Report the exact state reached, such as prepared, awaiting the user's click, or verified complete. Accepting a go ahead, opening a form or preparing a replacement does not make a token renewed, an account activated or a submission sent. Claim completion only after live confirmation, such as the created token row, the signed in identity, or an accepted submission status, and name the one user click still missing when that is the blocker.

- Verify the signed in identity from the live screen or screenshot before any capture, test request, submission, baseline or account change. An account named in the user's list or in memory is not proof of which account is signed in. Have the user confirm the account email or username shown on the profile or settings screen matches the required alias, cropped to that line, and stop and redo the signup when it does not match. A capture or before and after comparison from the wrong account can make a finding ineligible or unusable, so do not analyse it as hunt evidence.

- Give the exact link for the first screen and one action to take there. Wait for the user to confirm or send a screenshot before giving the next screen, instead of sending a wall of steps that assumes each screen looks as expected.

## Guide a manual terminal or API test as one block

- Never build a command by incremental edits across messages, such as adding one header, then replacing a body file, then adding a session header. Each edit drops a piece the user already had and forces another error round.

- Give one complete copy and paste block or script file that runs the whole sequence in order, including any handshake or session capture and the follow up call that reuses it. Test the exact syntax for the user's shell first with a dummy value, and watch shell quoting, because PowerShell mangles inline JSON quotes that work in other shells. State in the same message which shell and operating system environment it runs in, the exact folder and file name to paste or save it in, the region or endpoint it targets, and where its output lands, so the user never has to ask where to paste it or which shell to open.

- Have the script prompt for the key locally or read it from a local environment variable, and write only the response status and body to an output file. Tell the user before step one never to paste the command line, the key, a session identifier or a one time code into chat, and never to screenshot a screen or terminal line that contains them. Design each verification step so the code is typed only into the browser or form that asked for it, and say that before triggering the code, not after it arrives.

- When a signed request baseline fails, check clock skew against the server, the region endpoint and the key scope before interpreting any variant result. A baseline that fails for time or region reasons makes every variant result meaningless, so fix the baseline to a clean success first and rerun, rather than reporting variant statuses from a broken baseline.

- When the user asks for scripts to run on their PC, send one complete bundle first instead of one file at a time. Trace the entry script's local imports and data paths before sending, and include every module it needs, the dependency list, operating system fixes for their machine, the expected data layout and a short readme with the exact run commands and expected output. Sending a single file and waiting makes the user ask for each missing module in turn.

- Ask for the output file or the error text alone when something fails. Send a fresh complete block with the fix rather than telling the user which fragment to add or remove.

## Separate the sessions on a single project tool

- State the placement map before a two account test starts, naming which browser each account lives in, such as account A in the user's PC browser and account B in your cloud browser, and follow the placement the user chose. Verify the signed in identity in each browser before login or test steps, and close or move a session opened in the wrong browser before continuing. Do not claim an account has moved until that browser shows the right identity, because a second account left in the first browser mixes the sessions the test depends on separating.

- Run the accounts sequentially when the tool allows only one project or one browser profile. Capture account A, export it with a clear A label, log out of the target and the identity provider, close the capture browser, then reopen it and capture account B the same way.

- Never log both accounts into one browser or one project at the same time. A mixed capture cannot prove which session sent a request, so discard it and recapture cleanly rather than trying to untangle it.

- Verify each export offline before any swap test. Confirm it contains only that account's organisation, user and object identifiers and no identifier from the other account, record the exact identifiers to swap, and prepare the exact swap list before asking the user to touch the tool again.

- Create API keys only when the test needs one, and say so before the user creates it. Record that a key was created for each account so revocation can be confirmed at the end.

## Guide the swap test with exact syntax

- Give search strings in the capture tool query language, verified for that tool, not plain text guesses. For Caido HTTP History, a path search takes the form `req.path.cont:"endpoint.name"` rather than the bare endpoint name.

- Point to one specific captured request by its procedure or path and say exactly which menu entry to click, including any collection or tab choice the tool asks for next.

- List every place the identifier appears in that request, including the URL, headers and body, before asking the user to edit it. Tell the user to replace only the identifier value by copy and paste and to leave surrounding encoding such as `%22%7D` untouched.

- Send the swapped request once, as a read-only request, and read the result from the response status and body. Treat 403, 404 or 409 with no other account data as the control holding, and a 200 that returns the other account data as the finding to capture.

- If a token or key does appear in a screenshot despite the rules stated up front, stop, tell the user plainly, and have that credential revoked or rotated before continuing.

## Close out and confirm cleanup

- Confirm every account is logged out, every API key created for the test is revoked or rotated, and every raw capture or export containing live session material is deleted. Ask directly when any of that cleanup is unconfirmed instead of leaving it open.

- Record the verdict, the exact requests sent or swapped, the response status and whether cleanup is confirmed, so a later session does not repeat the capture or assume the keys are dead.

- Report a clean result as no finding for the requests actually tested. Do not widen one rejected swap or one clean API response into a claim that the whole surface is safe.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prefer a second identity provider account the user already controls for account B over creating a new account on the same provider, when the target accepts both. It separates the sessions more cleanly and avoids account creation limits.
