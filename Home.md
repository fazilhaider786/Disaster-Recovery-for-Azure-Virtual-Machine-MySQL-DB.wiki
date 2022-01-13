Welcome to the Disaster-Recovery-for-Azure-Virtual-Machine-MySQL-DB wiki!


Virtual machine backup/restore

Backup process:

The VM's are already backed up and the backup policy details should be similar to:

Full Backup:

Backup Frequency: Weekly on Sunday at 11:00 PM EST

Instant Restore: Retain instant recovery snapshots(s) for 2 day(s)

Retention of weekly backup point: Retain backup taken every week on Sunday at 11:00 PM for 3 Week(s)



How can we quickly restore machine if it goes down:

Follow the instructions below:

Sign in to Azure

* If you aren't already signed in to your account, sign in to the Azure portal.

*  In the Azure portal, select Virtual machines in Azure Services.

*  Select the particular machine which need to be restore.

*  After selecting that machine go to the Backup section.

*  Under Backup section there are Restore points using which we can restore or there is an option provided above for restoring VM.

*  Under Restore VM section it will ask you to select the restore point.

*  Under restore points you will get the options how you want to restore the VM on what policy basis and for what duration.


MySQL backup/restore

MySQL Backup Process

The backup files are not user-exposed and cannot be exported.

These backups can only be used for restore operations in Azure Database for MySQL.

You can use mysqldump to copy a database. A dump file can be used in several ways:

• As a backup to enable data recovery in case of data loss.

• As a source of data for setting up replicas.

• As a source of data for experimentation:

• To make a copy of a database that you can use without changing the original data.

• To test potential upgrade incompatibilities.

Azure Database for MySQL takes backups of the data files and the transaction log.

These backups allow you to restore a server to any point-in-time within your configured backup retention period.

The default backup retention period is seven days. 




MySQL Restore Process

Point-in-time restore 

Azure Database for MySQL allows you to restore the server back to a point-in-time and into to a new copy of the server. You can use this new
 
server to recover your data, or have your client applications point to this new server.

The following steps restore the sample server to a point-in-time:

* In the Azure portal, select your Azure Database for MySQL server.

* In the toolbar of the server's Overview page, select Restore.

* Fill out the Restore form with the required information:

* The page will be pop up similar to what we have above then we have to define the following options according to the requirement.

Restore point: Select the point-in-time you want to restore to.

Target server: Provide a name for the new server.

Location: You cannot select the region. By default it is same as the source server.

Pricing tier: You cannot change these parameters when doing a point-in-time restore. It is same as the source server.

* Once the restore finishes, locate the new server that is created to verify the data was restored as expected.

* Click OK to restore the server to restore to a point-in-time.


Some server parameters need to be configure manually:

time_zone - This value to set to DEFAULT value SYSTEM

event_scheduler - The event_scheduler is set to OFF on the restored server

VNet service endpoints - These rules need to be set up separately for this new server

Firewall rules and admin credentials will be copied over.

RTO/RPO

RPO

MySQL: Transactional logs are every 5 mins. Full backups occur once every week. Differential backups occur twice a day. this is based on the 
sku we're using.

VM: is this currently. can be modified as needed

backup {
frequency = "Weekly"
time = "23:00"
weekdays = ["Sunday"]
}

retention_weekly {
count = 3
weekdays = ["Sunday"]
}

RTO

MySQL: For a large or very active database, the restore might take several hours. When there are many requests, the recovery time for 

individual databases can increase. Most database restores finish in less than 12 hours.

VM: This is handled by BHG recovery time is sub 10 mins, but a test would probably be preferred to baseline. The restoration will take 10 to 

30 minutes depending on its size.

