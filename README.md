# Jenkins Automation - Odoo Database Backup & Restore

This repository contains Jenkins pipeline automation for backing up and restoring Odoo databases between servers.

## Overview

The pipeline automates the complete workflow of:
1. Creating a backup from a source Odoo server
2. Checking if the database exists on the target server
3. Dropping the existing database (if present)
4. Restoring the backup to the target server

## Prerequisites

- Jenkins server with:
  - Pipeline plugin installed
  - Shell execution capability
  - `curl` command available
  - JSON parsing capability (`readJSON`)
- Source Odoo server with accessible web database API
- Target Odoo server with accessible web database API
- Master password for both Odoo instances
- Network connectivity between Jenkins and both Odoo servers

## Pipeline Configuration

### Environment Variables

The following variables are configured in the pipeline:

| Variable | Description | Example |
|----------|-------------|---------|
| `ENV` | Environment identifier | `prod` |
| `DB_NAME` | Name of the Odoo database | `proyecta-master` |
| `MASTER_PASSWORD` | Odoo master password | `odoo` |
| `ODOO_SRC` | Source Odoo server URL | `https://source-odoo-server.com` |
| `ODOO_DST` | Target Odoo server URL | `http://192.168.1.138:8068` |
| `BACKUP_FILE` | Backup filename | `odoo_backup.zip` |

### Required Updates

Before running the pipeline, update these values:
- ⚡ `ODOO_SRC`: Replace with your actual source Odoo server URL
- ⚡ `ODOO_DST`: Replace with your actual target Odoo server URL
- ⚡ `MASTER_PASSWORD`: Use your actual master password (or preferably, Jenkins credentials)
- ⚡ `DB_NAME`: Set to your database name

## Pipeline Stages

### 1. Backup Database from Source
- Connects to the source Odoo server
- Creates a ZIP backup of the specified database
- Uses curl with retry logic and extended timeouts
- Displays backup file size upon completion

**Timeout**: Up to 2 hours (7200 seconds)  
**Retries**: 3 attempts with 10-second delays

### 2. Check Database Exists on Target
- Queries the target server for existing databases
- Determines if the target database already exists
- Sets `DB_EXISTS` environment variable for next stage

### 3. Restore Database to Target
- Validates backup file exists in workspace
- Drops existing database if present
- Restores the backup to target server
- Uses neutralize_database option for safety

**Timeout**: Up to 20 minutes (1200 seconds)

## Usage

### Setting up in Jenkins

1. Create a new Pipeline job in Jenkins
2. Configure the pipeline to use this repository
3. Point to the `jenkinsfile-proyecta` file
4. Update environment variables as needed
5. Run the pipeline

### Manual Execution

```bash
# The pipeline runs automatically, but you can trigger it via:
# - Jenkins UI
# - Jenkins API
# - SCM webhook triggers
```

## API Endpoints Used

The pipeline interacts with these Odoo web database API endpoints:

- `POST /web/database/backup` - Creates database backup
- `POST /web/database/list` - Lists available databases
- `POST /web/database/drop` - Drops a database
- `POST /web/database/restore` - Restores database from backup

## Post-Build Actions

- **Success**: Displays success message
- **Failure**: Displays failure message
- **Always**: Cleans up workspace (deletes all files including backup)

## Timeouts and Retries

- **Backup connection timeout**: 30 seconds
- **Backup max time**: 2 hours
- **Backup retries**: 3 attempts with 10-second delays
- **Restore max time**: 20 minutes

## Known Limitations

- Backup file is deleted after pipeline completion (no archival)
- Master password stored in plain text (security risk)
- Limited error handling for API responses
- No post-restore validation
- Workspace is completely cleaned after each run

## Troubleshooting

### Backup fails with timeout
- Increase `--max-time` value in Stage 1
- Check network connectivity to source server
- Verify database size and server performance

### Restore fails
- Ensure backup file was created successfully
- Verify target server has sufficient disk space
- Check master password is correct
- Review target server logs

### Database list not working
- Verify target server URL is correct
- Check JSON response format from API
- Ensure proper network access

## Security Considerations

⚠️ **IMPORTANT**: This pipeline has security issues that should be addressed:

1. Master password is hardcoded - use Jenkins credentials store
2. Sensitive data exposed in logs
3. No backup file encryption
4. No access controls on pipeline execution

## Future Improvements

See commit history for planned improvements:
- Implement Jenkins credentials for passwords
- Add backup archival strategy
- Improve error handling and validation
- Add notifications (email/Slack)
- Implement backup file integrity checks
- Add parametrized builds for flexibility

## Version History

- **Latest**: Increased timeout for backup creation
- Previous: Added post-build stages
- Previous: Refactored conditional backup/restore logic
- Initial: Basic backup and restore functionality

## Contributing

This is a personal automation project. For modifications:
1. Test changes in a non-production environment
2. Update this documentation
3. Commit with descriptive messages

## License

Internal use only

## Contact

Repository maintained by: odixan

