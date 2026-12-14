# Apply whole-percentage discounts

A clerk may discount a subtotal by up to ten percent. Preserve the zero-discount result. Leave the writer contract, stored totals and UI unchanged. The impact is limited to service callers. Roll back by restoring subtotal-only calculation and removing the new parameter at changed call sites.
