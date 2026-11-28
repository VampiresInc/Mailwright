# Mailwright 0.2.18 - Controller UI inbox fix

With Controller UI enabled at reload, opening a message uses Blizzard's native inbox row handler. This addresses the blocked-action error reported after opening a message, collecting its attachment, and closing the mailbox. Mailwright's selection checkboxes remain available. Shift/Ctrl shortcuts on native inbox rows and Mailwright's extra row tooltip details are available in the normal interface.

Verified in Forever with Controller UI enabled by clicking the attachment and closing the mailbox. Navigation using only a controller still needs separate verification.
