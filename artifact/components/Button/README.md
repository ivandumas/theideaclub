A pill-shaped call to action, in three weights.

**You provide:** a label of two to four words in sentence case, starting with a verb ("Start an idea"), and optionally one spark after the label.

- `.tic-btn`: the primary action. One per view.
- `.tic-btn-outline`: the second choice beside it.
- `.tic-btn-accent`: a single highlighted action on a quiet page, such as a seasonal offer. Its `ink` outline keeps it visible on `cream`.

Height is 48px; the focus ring is 2px `focus`, offset 3px.

**Don't** put two primary buttons side by side, set the label in uppercase, or use `tomato` as a button colour.

In code: `IdeaClub.Button({ label, variant, spark, href })`.
