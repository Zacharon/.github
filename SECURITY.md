# Security

## Report a problem privately

Open the repository on GitHub, choose **Security**, then **Report a vulnerability**. The report goes to me and is not public.

Please do not open a public issue for a security problem.

## What to include

- The repository, and the version or commit.
- The steps, so that I can repeat them.
- What someone could do with it.

## What to expect

These are one person's projects. There is no bounty and no paid support. Only the newest version gets fixes.

## Broken on purpose

Some folders hold unsafe code to prove that a scanner, a gate or a grader notices it. They are not bugs:

- `secure-pipeline`: `fixtures/insecure`
- `cloud-baseline`: `examples/insecure`
- `vuln-fix-log`: `vulnerable`
