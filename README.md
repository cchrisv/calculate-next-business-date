# Calculate Next Business Date

Salesforce Flow invocable action that returns the next available business date from a given DateTime, based on a specified Business Hours record.

## What It Does

Starting from a target DateTime, this action finds the next date and time when business hours are open. If the target DateTime already falls within business hours, it is returned unchanged. This is useful for SLA calculations, follow-up scheduling, and any automation that needs to respect your organization's business hours.

## Inputs

| Parameter | Type | Required | Description |
|---|---|---|---|
| Start Date | DateTime | Yes | The DateTime to evaluate against business hours |
| Business Hours Id | String | Yes | The Id of the BusinessHours record defining the schedule |

## Outputs

| Parameter | Type | Description |
|---|---|---|
| Next Business Date | DateTime | The next DateTime when business hours are open |

## Installation

Deploy to your Salesforce org using SFDX:

```bash
sf project deploy start --source-dir force-app
```

## Documentation

Full documentation, usage guide, and examples at **[professorflow.com/components/calculate-next-business-date](https://professorflow.com/components/calculate-next-business-date)**

## License

MIT
