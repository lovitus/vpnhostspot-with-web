# Candidate test signing

Run Signed test APK on master. With `candidate.json` present, both jobs use
the reviewed pin on master. Only the Web patch comes from the candidate.
Keep the environment restricted to master and review the exact run before approval.

For each verified candidate record its full commit, the SHA-256 of the current
master and candidate Web patches, and the Git tree ID after applying the
candidate patch to the pinned p4 base. Refresh the pin when master changes
its patch. Remove the file to sign the master patch again. Check the signed
build metadata, device ABI and certificate before installing with data preserved.
