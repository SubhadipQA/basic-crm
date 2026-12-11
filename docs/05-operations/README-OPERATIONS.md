# Operations, Backup, Restore and Release

## Local setup documentation to be completed after Phase 0

The project must document exact commands for:
- Building containers.
- Starting/stopping services.
- Installing PHP dependencies.
- Installing frontend dependencies.
- Running migrations on disposable local DB.
- Running seeders.
- Running tests.
- Building assets.
- Viewing logs.
- Resetting only disposable development data.

Do not guess commands before checking the actual repository.

## Backup requirements before production

- Database backup.
- Private file/document storage backup.
- Encryption and access control.
- Retention schedule.
- Backup monitoring.
- Restore procedure.
- Periodic restore test.
- Recovery Point Objective (RPO) and Recovery Time Objective (RTO) agreed by owner.

## Release checklist

- [ ] Owner-approved release scope
- [ ] All required tests pass
- [ ] Security review completed
- [ ] Dependency audit reviewed
- [ ] Database migration reviewed
- [ ] Backup completed and verified
- [ ] Rollback plan documented
- [ ] Environment variables verified
- [ ] Logs/monitoring ready
- [ ] Release notes prepared
- [ ] Owner approval recorded
- [ ] Deployment approval recorded separately
