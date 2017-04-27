At a high level this function takes in files, scans those that are SQL Server backup files, and then filters those down to the backups required to perform a restore based on passed in paramters

If we are passed dbatools backup history information (via the TrustDbBackupHistory switch), we reformat the object and it's data to match that returned from a backup file header.

For raw files, we pass them to Read-DbaBackupHeader to scan them. While this does have a performance hit, it's the only way to make sure we have valid SQL Server backup files and have accurate data to filter reliably.

Once we have all the required information we filter down the backups to those we need:
Group the backups by databasename to partition them.

Then for each database we find the last Full database backup taken before the point in time we've been asked to restore to.

Once we have the anchoring Full backup we can look for any Differential backups between that and the restore point, and select the latest one. We also filter these down to those that are based on the Full backup we picked above as a Differential can only be restored to the full back it's based on. The filtering is set so that even if we're missing a full backup, but have a full Transaction log chain we can restore from that.

If the user has asked us to IgnoreLogBackups, or the database is in Simple recovery mode then we ignore Transaction Log backups.

If we have a differential backup then we look for all Transaction log backups from that differential to the restore point. If we don't, then we take Transaction Log backups from the anchoring Full Database backup