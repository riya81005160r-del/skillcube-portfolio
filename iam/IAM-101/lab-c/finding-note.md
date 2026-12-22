# Finding Note: Active Accounts for a Person Who Has Left

Prayan Bank, internal audit finding raised by Meenal.


## Finding

An employee has left Prayan Bank, but their user accounts are still active. The accounts were not disabled after the employee's departure.

## Cause
The leaver process was not completed properly. The employee's departure information was not updated or communicated correctly through the HR record, so the IAM team did not disable the accounts on time.


## Risk

The former employee could still access sensitive bank information using their active accounts. This creates a risk of unauthorized access, data theft, and misuse of company systems. The last sign-in date should be checked to identify any suspicious activity after departure.
## Fix

The IAM team should immediately disable all active accounts of the former employee and revoke their access permissions. The security team should review the last sign-in activity for suspicious access. To prevent this issue in the future, HR should promptly update employee departure records and notify the IAM team. An automated leaver process should ensure that all accounts are disabled on the employee's last working day.

Built during SkillCube IAM training. All data is fictional (Prayan Bank).
