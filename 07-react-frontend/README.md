# React frontend

UI questions for internal tools and customer-facing apps: component state, data fetching, forms, accessibility, and building interfaces non-engineers can actually use.

These 30 exercises adapt public frontend interview reports and question guides to React. The linked company hashtags identify the source of the underlying exercise. React, the proposed solutions, and any added constraints are practice choices.

## Components, forms, and interaction

### 1. How would you build a controlled accordion that supports either one open section or several?

**Answer**

Represent expanded panels as a set of stable section IDs. Expose the set and a change callback to the caller. In single-open mode, replace the set when a new panel opens. Test that reordering sections preserves the intended open panel.

[#amazon](https://www.greatfrontend.com/interviews/company/amazon/questions-guides "GreatFrontEnd Amazon frontend interview guide")

### 2. How would you connect accordion headings and panels for assistive technology?

**Answer**

Put a native button in each heading and set its expanded state and controlled panel ID. Generate unique, stable IDs and hide collapsed panel content from both the accessibility tree and keyboard navigation. Use a named region for panels only when it improves navigation.

[#amazon](https://www.greatfrontend.com/interviews/company/amazon/questions-guides "GreatFrontEnd Amazon frontend interview guide")

### 3. How would you add optional arrow-key navigation to the accordion without breaking Tab?

**Answer**

Keep headings as native buttons in normal tab order. Intercept Up and Down on a heading to move focus, and support Home and End when useful. Keep focus movement independent of expansion and let the button handle Enter and Space.

[#amazon](https://www.greatfrontend.com/interviews/company/amazon/questions-guides "GreatFrontEnd Amazon frontend interview guide")

### 4. How would you build a contact form that handles client errors, server errors, and double submission?

**Answer**

Keep values until the server confirms success. Associate inline errors with their inputs, validate on the server, and distinguish field errors from an unavailable service. Use a pending state to prevent accidental repeats and an idempotency mechanism when duplicate sends matter.

[#amazon](https://www.fastprep.io/experience/amazon-frontend-engineer-interviews-21-experiences-part-1-of-2-cs59praq1p "FastPrep Amazon candidate report compilation")

### 5. How would you implement accessible tabs when each panel has an expensive initial fetch?

**Answer**

Use a tab list with a single tabbable tab and arrow-key navigation. With a slow panel, activate it on Enter or Space instead of on focus. Cache results by tab ID, and ensure a late response cannot change which panel is selected.

[#amazon](https://www.fastprep.io/experience/amazon-frontend-engineer-interviews-21-experiences-part-1-of-2-cs59praq1p "FastPrep Amazon candidate report compilation")

### 6. How would you keep a Like button correct when a user clicks twice before either request finishes?

**Answer**

Keep the confirmed state and latest intent separately. Serialize writes or use an API that accepts the desired state with version checks. Advance or reconcile the UI using the latest operation rather than blindly rolling back to the state before the first click.

[#amazon](https://www.greatfrontend.com/interviews/company/amazon/questions-guides "GreatFrontEnd Amazon frontend interview guide")

### 7. How would you implement a photo carousel with paging, caching, and retries?

**Answer**

Store the active image by stable ID, cache image requests by ID, and prefetch a bounded number of neighbors. Preserve the active page when another request fails. Let users retry the failed image and provide named previous and next buttons.

[#dropbox](https://frontendlead.com/discuss/t/dropbox-frontend-js-interview/720 "Dropbox interview candidate report")

### 8. How would you render a file explorer that supports expansion and adding files?

**Answer**

Use stable node IDs and parent relationships. Keep expansion and selection separately from the file data. Derive visible rows from expanded folders, and move focus to a sensible surviving row when an item disappears.

[#dropbox](https://www.greatfrontend.com/interviews/company/dropbox/questions-guides "GreatFrontEnd Dropbox frontend interview guide")

### 9. How would you build a weather screen that handles location changes and upstream failures?

**Answer**

Key data by normalized location and prevent an older request from overwriting a newer search. Render missing data explicitly, including an unset temperature. Show a timestamp and distinguish usable cached data from a fresh response.

[#dropbox](https://www.frontendinterviewhandbook.com/companies/dropbox-front-end-interview-questions "Front End Interview Handbook Dropbox question list")

### 10. How would you build an image gallery that stays usable with large photos?

**Answer**

Render thumbnail data and dimensions first to reduce layout shifts. Load a higher-resolution asset when a viewer opens and surface per-image loading and retry states. Give controls usable names and preserve focus when the viewer closes.

[#dropbox](https://www.frontendinterviewhandbook.com/companies/dropbox-front-end-interview-questions "Front End Interview Handbook Dropbox question list")

### 11. How would you keep a Connect Four board and its winner calculation in sync?

**Answer**

In a reducer, validate the chosen column and drop the piece into its lowest free slot. Check the four axes through the last move and mark a draw only when the board is full and there is no winner. Freeze moves after the game ends.

[#airbnb](https://www.greatfrontend.com/interviews/company/airbnb/questions-guides "GreatFrontEnd Airbnb frontend interview guide")

### 12. How would you translate a phone keypad sequence into live word suggestions?

**Answer**

Map each digit to its letters and prune by dictionary prefixes as you traverse combinations. Limit displayed matches and keep the raw number visible. Test repeated digits and keys without letter mappings.

[#dropbox](https://www.frontendinterviewhandbook.com/companies/dropbox-front-end-interview-questions "Front End Interview Handbook Dropbox question list")

## Data fetching and frontend architecture

### 13. How would you build a location typeahead that stays correct on a slow network?

**Answer**

Debounce requests, key results by the normalized query, and cancel or ignore stale responses. Preserve input focus, expose the active suggestion through combobox semantics, and test clearing a query while a request is in flight.

[#amazon](https://frontendlead.com/discuss/t/amazon-senior-fee/3159 "Amazon typeahead candidate report")

### 14. How would you implement infinite scrolling without losing the user's place on Back?

**Answer**

Append cursor pages and deduplicate records by ID. Save the loaded range and a scroll anchor when navigating away, then restore after rendering the necessary rows. Offer a keyboard-accessible load-more control and guard against repeated observer callbacks.

[#amazon](https://discuss.frontendlead.com/t/amazon-software-development-engineer-frontend-phone-screen/2526 "Amazon infinite scroll candidate report")

### 15. How would you fetch and render a task list one page at a time?

**Answer**

Keep the page or cursor in the request key and prevent concurrent requests from appending the same page. Distinguish an empty first page from the end of a list. Preserve already loaded records when a subsequent fetch fails.

[#atlassian](https://www.frontendinterviewhandbook.com/companies/atlassian-front-end-interview-questions "Front End Interview Handbook Atlassian question list")

### 16. How would you build a consent banner that persists a user's choices?

**Answer**

Define consent categories and their defaults before wiring optional scripts. Provide a way to change the choices, persist the policy version with the selection, and leave optional integrations inactive until the relevant consent is available. Test a changed policy version and unavailable storage.

[#atlassian](https://www.frontendinterviewhandbook.com/companies/atlassian-front-end-interview-questions "Front End Interview Handbook Atlassian question list")

### 17. How would you build a sprint board that supports moving issues without a mouse?

**Answer**

Key issues and columns by ID and offer a keyboard-operable move menu alongside drag and drop. Send each move with an expected revision when concurrent edits matter. Reconcile conflicts and announce the issue's resulting column.

[#atlassian](https://www.frontendinterviewhandbook.com/companies/atlassian-front-end-interview-questions "Front End Interview Handbook Atlassian question list")

### 18. How would you design a calendar UI that handles overlapping events and time-zone changes?

**Answer**

Query only the visible date range, keep timed event instants distinct from all-day dates, and convert to the display zone at the boundary. Group overlapping events during layout. Test daylight-saving transitions in the displayed zone.

[#dropbox](https://www.frontendinterviewhandbook.com/companies/dropbox-front-end-interview-questions "Front End Interview Handbook Dropbox question list")

### 19. How would you model a collaborative spreadsheet's viewport and editing state?

**Answer**

Key cell data and edits by stable row and column identity. Virtualize rendered cells without discarding the active editor, and preserve an accessible navigation model. Reconcile changes with a server revision or collaboration protocol and handle edits that race on the same cell.

[#dropbox](https://www.frontendinterviewhandbook.com/companies/dropbox-front-end-interview-questions "Front End Interview Handbook Dropbox question list")

### 20. How would you make a site support language changes without scattering translations through components?

**Answer**

Load language catalogs by feature and use locale-aware formatting for dates and numbers. Set document language and direction, account for plural forms, and use a declared fallback locale. Test long translations and right-to-left rendering.

[#dropbox](https://www.frontendinterviewhandbook.com/companies/dropbox-front-end-interview-questions "Front End Interview Handbook Dropbox question list")

### 21. How would you design a contacts UI that can search a large address book?

**Answer**

Keep a local index for an offline-sized address book and use a paginated server query when the dataset is too large. Separate selected contact identity from result ordering. Provide a predictable focus target after deleting or merging a contact.

[#dropbox](https://frontendlead.com/discuss/t/dropbox-frontend-js-interview/720 "Dropbox interview candidate report")

### 22. How would you diagnose a task UI whose edits disappear after navigating away and back?

**Answer**

Reproduce the failure with a small fixture and trace the edit from the event handler through state updates and persistence. Check for unstable keys, stale closures, and a refresh that replaces newer local data. Write a regression test that changes a task and navigates away and back.

[#dropbox](https://frontendlead.com/company-specific-questions/dropbox "FrontendLead Dropbox interview report compilation")

### 23. How would you add reliable timings to an internal frontend benchmarking utility?

**Answer**

Record named user interactions with Performance API marks, and compare equivalent runs on specified devices and data volumes. Report repeated measurements and distributions, and keep the benchmark's overhead small. Verify that stale marks do not carry into the next run.

[#atlassian](https://www.frontendinterviewhandbook.com/companies/atlassian-front-end-interview-questions "Front End Interview Handbook Atlassian question list")

## Utilities used in React applications

### 24. How would you debounce a React callback without recreating the timer on every render?

**Answer**

Keep timer state in a stable wrapper, invoke the intended callback with the latest arguments, and cancel pending work on unmount. Decide explicitly what should happen when the delay changes. Test rapid calls with fake timers.

[#google](https://www.greatfrontend.com/interviews/company/google/questions-guides "GreatFrontEnd Google frontend interview guide"), [#airbnb](https://www.greatfrontend.com/interviews/company/airbnb/questions-guides "GreatFrontEnd Airbnb frontend interview guide")

### 25. How would you add Cancel and Save Now behavior to a debounced draft editor?

**Answer**

Give the debouncer explicit cancel and flush operations. Cancel clears the timer and stored arguments. Flush invokes a pending call once and clears it. Keep save sequencing separate so an older in-flight save cannot overwrite a newer draft.

[#google](https://www.greatfrontend.com/interviews/company/google/questions-guides "GreatFrontEnd Google frontend interview guide"), [#airbnb](https://www.greatfrontend.com/interviews/company/airbnb/questions-guides "GreatFrontEnd Airbnb frontend interview guide")

### 26. How would you implement a React class-name helper for conditional styles?

**Answer**

Accept strings, nested arrays, and keyed conditions under a defined input contract. Flatten accepted values in order and include only enabled object keys. Keep CSS utility conflict resolution out of a plain concatenation helper.

[#meta](https://www.greatfrontend.com/interviews/company/meta/questions-guides "GreatFrontEnd Meta frontend interview guide")

### 27. How would you compare two nested form values for equality without serializing them?

**Answer**

Define the supported value types first. Compare primitives with agreed equality semantics, compare arrays in order, and compare plain objects by their own keys and nested values. Handle cycles with visited pairs or exclude them explicitly. Avoid running a deep check on every keystroke for large forms.

[#google](https://www.greatfrontend.com/interviews/company/google/questions-guides "GreatFrontEnd Google frontend interview guide")

### 28. How would you locate an equivalent DOM node in another render of a structurally identical page?

**Answer**

Record the sequence of child indices from the node to the agreed root and replay that sequence under the other root. Reject a missing segment and define whether text nodes count. Use stable data IDs when the trees may reorder between renders.

[#meta](https://www.greatfrontend.com/interviews/company/meta/questions-guides "GreatFrontEnd Meta frontend interview guide")

### 29. How would you connect a small event emitter to a React component?

**Answer**

Return an unsubscribe function from the subscription API, and iterate over a snapshot if subscribers can mutate the listener set during delivery. Subscribe with cleanup. For an external state store, pair a subscription with a consistent snapshot through React's external store API.

[#google](https://www.greatfrontend.com/interviews/company/google/questions-guides "GreatFrontEnd Google frontend interview guide")

### 30. How would you model editable component data so consumers can react to a change in a specific field?

**Answer**

Keep updates immutable and return a new snapshot for actual changes. Compare the previous value for the changed field and notify only its subscribers when it changes. Provide unsubscription and test two subscribers receiving independent updates.

[#airbnb](https://www.greatfrontend.com/interviews/company/airbnb/questions-guides "GreatFrontEnd Airbnb frontend interview guide")
