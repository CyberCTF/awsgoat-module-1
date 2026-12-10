# Upstream

| | |
| --- | --- |
| Project | AWSGoat |
| Repository | https://github.com/ine-labs/AWSGoat |
| Version | master (no releases) |
| Commit | 0ca9678211403d94bf42b53c6d575f2c59c89270 (2026-11-04) |
| Licence | MIT |

That commit, unchanged, without its Git history, split in two:

- `cloud/` is its `modules/module-1/` (the Terraform root module this lab applies, as upstream's
  GitHub Actions workflow does), with the launcher's `cloud/lab.yml` added;
- `app/` is everything else but `modules/` (README, licence, attack and defence manuals,
  `policy/`, upstream's workflows). Module 2 is the `awsgoat-module-2` lab.

To update: replace both from a newer commit the same way, and change this table.

Changes since the previous commit (b24869ad, 2025-05-20): the EC2 instance is a t3.micro instead
of a t2.micro (no longer Free Tier eligible); module 2's pages got layout fixes.
