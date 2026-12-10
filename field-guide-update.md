# Mission 02 — Field Guide Update

## Useful Command / Tool
`curl.exe http://metadata.services.cityinthe.cloud:1338/latest/meta-data/instance-type`

**Use:** Retrieves EC2 instance metadata such as the instance type from the training environment.

## Vulnerability-Prioritization Concept
CVSS does not automatically determine priority. Consider exposure, asset criticality, active exploitation, and compensating controls.

## Useful Service / Reconnaissance Discovery
The AWS EC2 Instance Metadata Service (IMDS) provides instance information such as availability zone, IAM role information, instance type, and AMI information. Treat metadata access as security-sensitive and follow the lab's authorized scope.

## Troubleshooting Lesson
**Problem:** I initially had trouble determining which metadata paths to query.

**Cause:** Different information is stored under different metadata endpoints.

**Fix:** Start with the metadata path and identify the specific category of information needed.

**Remember:** Check the metadata path carefully when the first query does not give the expected information.

## Worth Remembering
During authorized reconnaissance, identify what information you already have, what is missing, and which approved tool or endpoint can provide it. Document commands and results so the work can be repeated and reviewed.

## Evidence to Add
Add a screenshot of the lab result with any sensitive values removed.
