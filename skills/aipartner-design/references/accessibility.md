# Verify accessible operation

Determine the applicable standard and scope. These selected WCAG 2.2 web checks support review. A claim of conformance requires evaluation of all applicable criteria and complete processes.

## Exercise a complete task

Use native controls where available. With only the keyboard, enter, change, submit, recover from an error and leave. Check logical order and a visible keyboard focus indicator (SC 2.4.7). Separately, check that author-created content never fully obscures the focused component (SC 2.4.11). Both are AA. Aim to show it fully. Verify modal focus entry and return.

Check accessible name, role, state and description. With a screen reader, confirm the label, useful error message and async outcome are announced once. For a failed payment, preserve editable fields and associate each correction with the affected control. Provide an alternative to drag actions.

## Measure and qualify

- SC 1.4.3 AA requires 4.5:1 for ordinary text and 3:1 for qualifying large text, subject to exceptions. Check SC 1.4.11 separately for required non-text visual information.
- SC 2.5.8 AA uses 24 by 24 CSS pixels with exceptions including spacing. A project may choose larger targets for comfort. Test adjacent controls with a finger.
- Check reflow, text enlargement, non-color status cues and reduced motion. Report device, input method, checks actually run and missing evidence.

## Sources

- [W3C — WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [W3C — text contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
- [W3C — reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html)
- [W3C — focus not obscured (minimum)](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html)
- [W3C — target size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)
- [WAI — images](https://www.w3.org/WAI/tutorials/images/)
- [W3C — focus visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html)
