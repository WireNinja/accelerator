# Translation dependency cleanup

Removes `laravel-lang/common` from the runtime dependency graph. Existing published translations remain available through Laravel's translator.

The application installer inspects the target application's command list. It only invokes the optional translation publisher if `lang:add` is installed, and fails explicitly if it cannot inspect application commands. No production data migration or application reset is part of this dependency change.

`accelerator.backup.enabled=false` now also prevents backup filesystem/configuration overrides, not only scheduled commands. This allows existing applications to retain their established backup pipeline.

Requires Filament 5.12 or later and uses the current notifications polling and lazy table loading APIs. The existing OAuth notification test reads Filament's scoped notification mailbox instead of the retired session payload format, preserving the same count, title and status assertions.

Verification: the six existing library tests pass with 43 assertions, and the existing PHPStan command reports no errors. No runtime notification or email is sent by these tests.
