
# ROLLBACK PLAN

## Change Information
- Change ID: CHG-2026-002
- Project: Mlima College Network Infrastructure
- Change: Lab D Network Expansion
- VLAN: 50
- Network: 10.10.50.0/26

## 1. Rollback Triggers
Rollback will be initiated if:
- VLAN 50 connectivity fails.
- DHCP does not allocate IP addresses.
- Existing VLAN connectivity is disrupted.
- Trunk configuration causes unexpected network problems.
- Critical services become unavailable.

## 2. Rollback Preparation
- Stop further implementation.
- Notify the Group Leader.
- Preserve error messages and test results.
- Locate the pre-change configuration backups.
- Record the reason for rollback.

## 3. Rollback Procedure

### SW-ACC-05
- Use the pre-change backup as a reference.
- Reverse only the configuration changes introduced by CHG-2026-002.
- Do not overwrite unrelated existing configurations.
- Verify existing VLANs, trunks and management connectivity.

### SW-CORE-01
- Restore the pre-change configuration from:
  Configurations/Pre-Change/SW-CORE-01_PRE_CHANGE_BACKUP.txt
- Remove VLAN 50 SVI if it was introduced by this change.
- Remove VLAN 50 from the relevant trunk if it was added.
- Verify existing routing and gateways.

### Server1
- Remove or restore the new DHCP scope if it was introduced.
- Restore the previous DHCP configuration.
- Verify existing DHCP services.

## 4. Post-Rollback Verification
- Verify existing VLANs.
- Verify trunk connectivity.
- Test existing VLAN gateways.
- Test DHCP allocation for existing users.
- Test server connectivity.
- Record actual results.

## 5. Rollback Completion Record
- Rollback performed: Yes / No
- Date and time: To be recorded
- Performed by: Network Administrator
- Reason: To be recorded
- Verification results: To be recorded
- Group Leader notification: To be recorded

## 6. Important Note
Only configurations introduced or modified under CHG-2026-002
will be reversed. Existing unrelated network configurations
must remain unchanged.
