# Restaurant menu choice demonstration

An educational adaptation of Study 1a in Romero and Biswas (2016), ready for GitHub Pages. It uses the two supplied original menu images, offers all eight dishes, and explains the condition and published findings after submission.

## Open it

Open `index.html` in a modern browser. The images, styling and JavaScript are embedded in this one file. No installation, build step or third-party service is required.

## Publish on GitHub Pages

1. Create a repository named `healthy-choice-demo`, or choose a repository dedicated to this demonstration.
2. Upload `index.html` and this `README.md` to the repository root. Upload the actual files, not the ZIP archive or its enclosing folder.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select **main** and **/(root)**, then save. If your default branch has a different name, select that branch instead.
6. Once deployment completes, use the URL shown by GitHub Pages. For the repository above, the expected project address is `https://valeriosouza-neto.github.io/healthy-choice-demo/`.

Use a separate repository if you want to keep an existing CV website independent. Do not replace its index file.

GitHub documentation: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Behaviour

- Every fresh browser-tab session has an independent 50% chance of either condition, using the browser's cryptographic random number generator. This is independent assignment, not a quota guaranteeing equal group sizes.
- The assigned menu appears immediately. The hypothesis, condition label and paper title are revealed after submission.
- The figure, response order and feedback label use one shared condition definition. The previous figure is hidden during a new assignment, and responses appear only after the assigned image has decoded. Submission also checks that the displayed figure belongs to the assigned condition.
- All eight original dishes are available. Response groups follow the same left/right ordering as the assigned menu.
- Salads are coded as healthy; burgers/sandwiches are coded as unhealthy, following the paper.
- Refreshing retains the condition, draft choice and submitted feedback within the same tab, where browser session storage is available. No attempt is made to identify or track unique people. Browsers may copy tab storage when duplicating a tab.
- After feedback, visitors can compare both menus or explicitly try a fresh random assignment. A fresh assignment can be the same as the previous one.
- If session storage is blocked, the task still works in memory; reloading then starts again.
- Both menu sections are visible side by side on initial display, including small screens. Use **Enlarge menu** to read details in a horizontally scrollable view, and **Fit both pages** to restore the full view. A text version and keyboard-accessible choices are also available. The two sections never stack vertically in the stimulus.
- No responses are uploaded, no aggregate visitor statistics are generated, and no analytics or external assets are loaded. The DOI link opens only when clicked. A hosting provider still handles ordinary page requests.

## Interpretation and fidelity

The prompt adapts the published description of the procedure; it is not an exact quotation from an original questionnaire. The original study told participants the menu came from a new restaurant and that prices and portions were equivalent, then asked them to choose a dish.

Original Study 1a included 48 respondents, evenly randomly assigned to two groups. Healthy choices were reported as 58.33% in the healthy-left condition and 29.16% in the healthy-right condition. The demonstration retains the published percentage precision.

Feedback distinguishes the more common response within each condition from a causal conclusion about an individual. One person's choice cannot confirm or disprove the between-group prediction. Both response categories occurred in both conditions.

This demonstration omits the original recruitment context, compensation and demographic questions. It adds selectable response cards and an explanatory debrief. It is an educational adaptation, not a complete replication or a tool for collecting research data. Responses after a debrief are exploratory repeat attempts.

## Source and attribution

Romero, M., & Biswas, D. (2016). Healthy-left, unhealthy-right: Can displaying healthy items to the left (versus right) of unhealthy items nudge healthier choices? *Journal of Consumer Research, 43*(1), 103–112. https://doi.org/10.1093/jcr/ucw008

Method and results were checked against the supplied advance-access article (pp. 6–7); the two menus match Web Appendix A (p. 2). Menu images were embedded unchanged from the supplied files. Menu text is also transcribed for accessibility. Original stimulus images and associated source material remain the property of their rights holders; no new licence is granted for them.

## Editing

All editable code is in `index.html`. The eight options and their classifications are in `DISHES`; feedback text is in `renderResults()`. The two menu images are base64 data URLs in `MENU_IMAGES`. When modifying assignment, response options or stimulus layout, reconsider whether the explanation still accurately describes the resulting task.
