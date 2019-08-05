During the scheduled maintenance to the Avrae infrastructure today, approximately 25,000 documents (consisting of characters, uvars, and snippets) failed to import into the new database. This analysis details what the root cause of these failed imports is, our steps to investigate and mitigate, and how we fixed the issue.

# Timeline

Times are in CST (UTC -5).
- 11:00: Migration begins. Avrae services are brought offline.
- 11:05 - 11:25: MongoDB is dumped and copied to DocumentDB.
- 11:30: Avrae services, now running on AWS, are brought online.
- 11:45 - 12:00: Users begin to notice missing data. Initially, this is not a cause for much concern, because the amount of data missing was believed to be very low (~0.002%).
- 12:00 - 13:30: A hotfix to resolve an unrelated issue is created and rolled out. Engineers have lunch.
- 13:45: Further database queries are run, and it is discovered that the amount of data that failed to migrate is significantly higher than expected (up to 20% of characters).
- 14:00: The decision to rollback until data issues have been resolved is made. AWS services are shut down, and DO services are spun back up.
- 14:00 - 15:00: Further investigation into the root cause of why so much data might have failed to migrate is done (see Root Cause below). The offending data is deleted and the database is remigrated.
- 15:00: DO services are brought offline, and AWS services are spun back up, completing the migration.

# Report

At 11:00am CST, we began the migration of Avrae infrastructure from DigitalOcean (where Avrae has been hosted for the last 1.5 years) to Amazon Web Services. The first steps we took was shutting down the bot and API service, which ran smoothly.

After shutting down the service, our next step was to migrate all the user data from the DO server (specifically, a MongoDB server running on a VPS) to an AWS “DocumentDB with MongoDB Compatibility” cluster. This involved a few steps:
- Dumping the existing database to an S3 storage bucket. This was done using the mongodump utility, which output a directory representing the data in MongoDB. That directory was compressed and uploaded to S3.
- Restoring the data to DocumentDB from the dump files. We used the mongorestore utility for this purpose.

Soon, by 11:30am CST, we started up the Avrae services on AWS. At this time, users began to note discrepancies between the data that was on the old MongoDB instance and what was shown on Avrae (connected to DocumentDB) - missing user variables, characters, and snippets.

At this point, we began investigating how much data was affected, and some reasons as to why the data may have gone missing. During the process of the mongorestore command, we noted a certain error: “error: Unsupported BSON : has null character in string.” According to the AWS documentation, this was expected - we wrote a script to check what documents contained such a null byte by recursively checking every document field. 59 documents contained a null byte in a string, and we did not expect those to import.

However, after running further queries on the database, we noticed that far more than 59 documents were missing in DocumentDB - the total number was actually closer to 25,000! After a quick discussion, the decision was made to roll back to DigitalOcean until we could resolve the data issue.

After some further investigation, we determined the root cause of why so much data was failing to import (see Root Cause below). After deleting the offending documents from the source database, we reran the database migration and queried the database to ensure that 100% of the data made it over safely.

Soon after, DigitalOcean services were brought back offline, and the AWS services were restarted.

# Impact

- Between the hours of 11:30 - 14:00 CST, many characters and user variables on Avrae appeared to be missing.
- Any changes to the database during this period were also lost after rolling back to DigitalOcean.

# Root Cause

We had known before that 59 documents contained null bytes in a string, something supported by MongoDB but not by DocumentDB. During a test migration, we had noticed the presence of warnings notifying us of this difference, but believed that it would only affect those 59 documents.

The mongorestore utility inserts documents from a dump back into a database in batches.

During the process of the restore, if the restore utility encountered one of those documents containing a null byte in the middle of inserting a batch, it would fail to import the rest of the documents in that batch. We theorize that it uses batches of 1000, given the number of failed documents.

After dropping the offending documents from the source database, no warnings appeared during the restore process, and querying the database showed that the number of imported documents matched what was expected.
