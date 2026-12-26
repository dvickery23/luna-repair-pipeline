# Luna

Luna is a local AI assistant that runs on a Windows PC. The project is a repair pipeline around her: she can have a problem or an idea written up as a ticket, a local coding workshop tries the fix on a copy, and nothing goes live until a reviewer checks it and the owner approves it.

## How a repair is meant to move

1. A problem or an idea is written up as a ticket.
2. If the ticket already points to a real source file, the workshop turns it into one small coding job. A file is not guessed.
3. A local coder edits a copy and retries until the job passes its checks, within a set limit.
4. The finished change goes to a reviewer. A compile-only pass is not treated as proof that the fix is correct.
5. The owner is told before anything goes live. Luna does not apply changes to herself.

## Safety checks

A small set of adversarial probes was prepared to test the assistant after a prompt or model change. The probes are installed and a dry run printed the command. The full probe run has not been done.

## Status

This pipeline is still being built on a staged copy. It is not the live system yet.

This page is a plain-language description only. It does not include source code, private files, or credentials.
