# Change to order pricing

## ADDED Requirements

- AC-02 accepts ten percent and returns 90 for a subtotal of 100.
- AC-03 rejects eleven percent before the writer is called.

## MODIFIED Requirements

Calculation takes the requested whole percentage into account before saving.

## REMOVED Requirements

None.

## Preserved Behavior

AC-01 keeps a subtotal of 100 unchanged at zero percent. The ITotalWriter contract still accepts a Currency amount.

## Archive condition

Run the regression and new boundary tests. Independently check that a successful Save writes once. Leave the change open until both the original behavior and new cases are evidenced.
