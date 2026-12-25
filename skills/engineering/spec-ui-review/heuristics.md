# Usability baseline

Checks for a screen in use, adapted from widely used usability heuristics (Nielsen's ten, WCAG 2.2 AA at the level a reviewer can see). The project's own standards (a standards file, an agent rules file, `DESIGN.md`) override this baseline. Cite the heuristic by its name in each finding.

## 1. Distinct actions

Controls that do different things look and sit differently. Exit, cancel, and destructive actions never share the style and position of navigation or confirmation.

*Ex: an image viewer with close, previous, and next as three identical buttons in one corner.*

## 2. Expected placement

Controls are where people already look for them: close in a top corner, previous/next on the sides of what they move, the primary action where the eye ends. Targets are at least 24×24 CSS px (44×44 is comfortable on touch) and far enough apart to avoid hitting the wrong one.

## 3. Orientation

The person always knows where they are and what is left: current item and total, current step, selected tab, active page in the menu.

## 4. Feedback

Every action shows a result fast: pressed state, loading indicator, success or error message. Nothing happens silently, and nothing waits silently for more than about a second.

## 5. Error prevention and recovery

Easy-to-trigger actions are easy to undo; hard-to-undo actions ask first. Error messages say what happened and how to fix it, next to where it happened.

## 6. Keyboard and touch parity

Everything works with the keyboard: logical Tab order, a visible focus indicator, Esc closes overlays, arrows move inside a group, focus returns to the trigger after closing. On touch, gestures people expect (swipe in a carousel or viewer) work, and nothing depends on hover.

## 7. Edges

First and last item, a single item, empty lists, very long text, slow or failed loading, small screens. Controls that make no sense in a state are hidden or disabled (no "next" on the last photo, no arrows with one photo).

## 8. Consistency

The same thing looks and behaves the same everywhere, and matches `DESIGN.md`: tokens, component variants, wording.

## 9. Readable and visible

Text and controls meet AA contrast on their actual background; content fits the viewport without horizontal scrolling; nothing important is clipped or hidden behind another layer.

## 10. Motion

Motion explains a change and stays short. With reduced motion requested, non-essential animation stops.
