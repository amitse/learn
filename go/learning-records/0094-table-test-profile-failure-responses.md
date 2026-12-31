# Learning Record 0094 — Table-Test Profile Failure Responses

Put the incoming request state and wrapped lookup error in separate columns. Two rows use the same lookup deadline error but require different behavior (504 JSON versus no response write); the third keeps the caller active and changes the error to lookup-only cancellation (502 JSON). Assert the absence of writes with a spy, not the recorder’s default status.

## Evidence
The lesson is prepared; learner completion has not been observed. The drill moves the inbound cancellation check below the timeout branch and asks the learner to predict which named subtest fails before rerunning it.
