# Detection queries

All queries run against the `access-logs` index built by [`2-enrichment.console`](../pipeline/2-enrichment.console).
KQL goes in Discover or a detection rule. ES|QL goes in Discover's ES|QL mode.

## 1. Logins far from every office

```kql
Action : login and Result : success and nearest_office_km > 100
```

## 2. Access to another department's resources

```kql
cross_department : true
```

## 3. Activity after an employee's last day

```kql
after_end_date : true
```

Summary per former employee:

```esql
FROM access-logs
| WHERE after_end_date == true
| STATS attempts = COUNT(*), source_ips = COUNT_DISTINCT(AccessIPAddress),
        allowed = COUNT(*) WHERE Result == "success"
  BY EmployeeID, employee_dept, employee_end_date, @timestamp
| SORT @timestamp
```

## 4. Correlation: what happened after each off-site login

Lists every off-site login with what the same account did in the same minute, split into requests
that were allowed and requests that were denied.

```esql
FROM access-logs
| WHERE nearest_office_km > 100
| STATS logins = COUNT(*) WHERE Action == "login",
        own_dept_allowed = COUNT(*) WHERE cross_department == false AND Result == "success",
        other_dept_denied = COUNT(*) WHERE cross_department == true AND Result == "failed",
        km_from_office = MAX(nearest_office_km)
  BY @timestamp, EmployeeID, employee_dept
| WHERE logins > 0
| SORT @timestamp
```

## 5. Burst access, without using location

In normal use no account touches more than one resource per minute, so a threshold of 10 leaves a
wide margin. This finds the same 14 sessions as detection 1 and would still work if an attacker
connected from near an office.

```esql
FROM access-logs
| WHERE Action IN ("access", "print")
| STATS requests = COUNT(*), denied = COUNT(*) WHERE Result == "failed"
  BY @timestamp, EmployeeID
| WHERE requests >= 10
| SORT requests DESC
```

## 6. Data-quality check

Accounts and resources in the log that are missing from the lookup tables. This should return
nothing. If it doesn't, fix the reference data before trusting detections 2 and 3.

```kql
employee_known : false or (Action : (access or print) and not resource_department : *)
```
