# Linux Fundamentals Part 1

Platform: TryHackMe  
Status: Completed  
Completion confirmed: December 24, 2026  
Environment: Authorized Ubuntu training VM

## Room overview

This hands-on room introduces Linux terminal navigation, file inspection, text searching, and shell operators. It builds foundational skills for investigating Linux endpoints and reviewing security logs.

## Topics covered

- Deploying and interacting with a Linux virtual machine.
- Identifying the current user and working directory.
- Navigating directories and reading file contents.
- Finding files and filtering text by keyword.
- Understanding shell operators for command execution and output redirection.

## Commands and operators

| Command or operator | Purpose |
| --- | --- |
| `whoami` | Display the current effective username. |
| `echo` | Print text or variable values. |
| `pwd` | Display the current working directory. |
| `ls` | List directory contents. |
| `cd` | Change directories. |
| `cat` | Display file contents. |
| `find` | Locate files and directories. |
| `grep` | Search text for matching patterns. |
| `&` | Run a command in the background. |
| `&&` | Run the next command only if the previous command succeeds. |
| `>` | Redirect standard output to a file, replacing its contents. |
| `>>` | Append standard output to a file. |

## SOC application

Linux terminal skills support log triage, suspicious file identification, and endpoint investigation. For example, searching an authorized training log for authentication failures helps an analyst identify events requiring further review.

Illustrative practice commands (not recorded lab findings):

```bash
grep "Failed password" auth.log
grep -c "Failed password" auth.log
find . -type f -name "*.log"
```

The first command returns matching lines, the second counts them, and the third locates log files beneath the current directory. Analysts should preserve original evidence and investigate context before classifying activity as malicious.

## Completion reference

[View the TryHackMe room](https://tryhackme.com/room/linuxfundamentalspt15vm)

This entry documents completed training, not a production incident. Completion is self-reported; no screenshot or score was supplied.
