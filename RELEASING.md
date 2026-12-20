# Release checklist

1. Confirm ownership, maintainer access, attribution, license notices and a working private reporting channel. Keep repositories private until the publication decision.
2. Scan all reachable revisions and pending files for secrets, private endpoints, personal data and media metadata. Inspect the fictional fixtures manually. Stop if anything is unresolved.
3. Build from a clean checkout. Run record, browser, permissions, backup and recovery tests on supported platforms. Publish known limitations with the tested version.
4. Push approved commits to the primary forge. Verify all four mirrors and default branches before changing visibility. Preserve review and prohibit force pushes. Test contribution templates from a non-owner account.
5. For the first preview, publish source only. Verify anonymous access to source, license, guides and reporting instructions. Tag the exact tested commit and keep the previous version recoverable. Treat public copies as permanent.
