# Working on subtitle-cleanup

## Repository checks and documentation

Review `movie_sub_finder.sh` and `tv_sub_finder.sh` together. Keep dry-run defaults safe. Document CLI or in-file settings, Bash and utility requirements, installation, supported versions, media paths, matching rules and updated usage examples. Explain deletion scope, backup and recovery limitations.

Run `bash -n` on each script. Use copies pointed at a temporary library with DRY_RUN=true. Check unmatched subtitles, multiple videos, missing videos, mixed-case extensions and spaces. Verify preview output and unchanged files. Never test on a real library.

## Every pull request

For every pull request, review README.md and all affected documentation against the proposed source and configuration. Update them in the same PR whenever functionality, configuration, dependencies, architecture or usage changes. Never change working settings just to match prose.

Remove obsolete claims and distinguish plans from implemented behavior. Keep the README concise and organized. Use inventory tables where useful and link longer guides separately. Never expose credentials, tokens, passwords, API keys or other secrets in examples, diffs, logs or PRs.

Before completion, verify paths, links and examples, run the relevant checks above and review the staged diff for secrets. Run `git diff --cached --check`. In the PR description summarize documentation updates or briefly explain why none were needed. Report checks and any validation gaps.
