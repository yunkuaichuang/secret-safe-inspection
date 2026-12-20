---
name: secret-safe-inspection
description: Inspect secrets and environment values without exposing them
---

# Inspect secrets and environment values without exposing them

## Decide what counts as a secret before you look

- Treat keys, tokens, passwords, private keys, session values, cookies and account identifiers as secret before you open a file or run a command.

- Treat any value whose key name matches a secret pattern as secret even when the value looks short or harmless.

- Treat a multiline value as fully secret because masking that covers only the first line still exposes every later line.

- Stop and choose a presence check when a command would print a whole line, a whole file or a whole environment block.

## Check presence without printing values

- Check only the key name, a count, a length or a boolean result when you verify that a secret exists.

- Write a small script that prints `True` or `False` and a length and never prints the value itself.

- Count matching key names without echoing the matching lines.

- Verify a format by testing length, prefix or parse success and report only the test outcome.

- Ask the user to write a secret into a file or environment themselves when the value must move and never ask them to paste it into chat.

## Handle multiline and encoded values safely

- Assume a private key stored with escaped newlines or real newlines can still print in full from one grep or print statement.

- Read a secret file through a script that returns only presence, length and a hash match result.

- Compare two secret values by comparing hashes inside the script and printing only whether they match.

- Keep secret values out of command arguments, URLs, log lines and delegated briefs.

- Put the secret handling rule into a delegation brief in plain words when a delegate must check an environment value.

## Report and recover after exposure

- Report an exposure by naming the key, the time and the place it appeared without repeating any part of the value.

- Treat any secret that reached tool output, chat or a log as exposed even when it appeared only once.

- Recommend rotation and revocation for an exposed secret and name the service where the replacement must be registered.

- Verify a replacement by a harmless signed or authenticated check that returns a status code and never prints the new value.

- Delete temporary secret files with a secure delete and confirm the path no longer exists.


## Alternatives for better results

- Ask the service provider for a key identifier or fingerprint that proves which key is active without revealing the key.

- Use a secrets manager or a restricted environment file with file permissions that limit reads to the service account.

- Run the presence check inside the target container or host so the value never crosses into chat or a copied file.
